# IAM PRIVILEGE AUDIT
## Auditing Azure RBAC permissions and privileged access across a training tenant.

## Scenario
After a recent incident, top management asked for a full review of who has access to what across the Azure tenant. This audit focuses strictly on Azure RBAC (resource-based access control), which governs who can manage deployed Azure resources, rather than Microsoft Entra directory roles.

## Environment
Live multi-user Azure training tenant, Operative (Reader) access.

## Investigation


**Stage 1 (Access Control):** The starting point for any access audit is the Access Control (IAM) blade, which sits on every scope in Azure (management group, subscription, resource group, and individual resources). Clicking through the portal manually isn't practical at scale, so role assignments can be exported as `.csv` or `.json`. The subscription is the highest scope that lets you include child objects in the export, making it the best baseline pull. Reviewing the exported `Role_Assignments.csv` uncovered an account holding redundant `Owner` roles across multiple scopes, with the first flag sitting in the `RoleAssignmentDescription` column at the subscription level. One blind spot to keep in mind here is that the CSV shows assigned groups, not the users inside them (which gets risky with dynamic Entra groups), and it can miss orphaned accounts left behind after deletion.

<img width="1170" height="395" alt="RBAC0" src="https://github.com/user-attachments/assets/454de76d-ccc0-40ad-ac5f-93c4afa633cd" />

<img width="1060" height="401" alt="RBAC11" src="https://github.com/user-attachments/assets/1dd7738c-e0e3-470c-a62c-e62f700dc6ae" />



**Stage 2 (Command Line):** Next, I moved to Azure CLI, which is scriptable, repeatable, and exposes deleted accounts that the portal often buries. Running `az role assignment list --resource-group rg-madhatlabs-prod-cus` returned all assignments on the production resource group, but with empty `principalName` fields because my operative account is scoped too narrowly for the CLI's secondary lookup to Microsoft Entra. Cross-referencing the CLI output with the exported `az_roles_export.json` file revealed one assignment where `principalName` was genuinely blank (`null`). The user had been deleted from Entra ID, but their RBAC permission was never revoked. The second flag was in the `description` field of that orphaned assignment.

<img width="1638" height="979" alt="RBAC22" src="https://github.com/user-attachments/assets/554d931b-6524-46e1-a440-ad347188ac15" />

<img width="1830" height="951" alt="RBAC33" src="https://github.com/user-attachments/assets/779d1e7d-ffcf-4f9f-9588-e8b953fe78d1" />



**Stage 3 (Azure Resource Graph):** Instead of checking one scope at a time, Azure Resource Graph lets you query the raw Azure Resource Manager (ARM) database across the entire tenant in a single KQL query. I queried the `authorizationresources` table for `microsoft.authorization/roleassignments` using the orphaned account's `principalId` from Stage 2. Filtering directly on that `principalId` returned no results because of my operative account's limited permissions, so I dropped the `principalId` filter and filtered on `description contains "MadHat"` to inspect visible role assignments and confirm the stale `principalId`.

<img width="1920" height="1200" alt="RBAC44" src="https://github.com/user-attachments/assets/fd080bb6-b545-4083-8632-d61d6c1ad203" />



**Stage 4 (Privileged Identity Management):** All three previous methods only show active access and miss who is *eligible* to elevate. Privileged Identity Management (PIM) fills that gap. Under **Manage -> Azure resources**, I selected the **Mad Hat Labs** subscription and the `rg-madhatlabs-rbac` resource group, clicked **Manage resource**, went into **Assignments**, and hit **Export** to pull both eligible and active permissions. At the resource group level, the report also resolved account names, which exposed an unwanted user containing the word `"delete"`.

<img width="1920" height="1200" alt="RBAC55" src="https://github.com/user-attachments/assets/43e4e3f7-9dda-4db4-8121-38faeb9872d4" />

<img width="1902" height="549" alt="RBAC6" src="https://github.com/user-attachments/assets/d5899df8-a1e1-4a96-a6ef-54319364fdbe" />

<img width="1236" height="704" alt="RBAC77" src="https://github.com/user-attachments/assets/8d2597bc-46a3-4526-a9a9-bb42711f78e5" />



**Stage 5 (The Hunt):** The final task was to track down an over-provisioned `Owner` account inside a hidden resource group by activating eligible access on my operative account. This turned out to be a two-step PIM chain. First, under **My roles -> Groups**, I activated the only available group: `madhat-operatives-pim`. That group didn't grant direct resource access on its own, but it unlocked two new eligible **Operative** role assignments under **My roles -> Azure resources**: `rg-madhatlabs-rbac` and the hidden resource group `rg-madhatlabs-hidden-pim`. Once I activated `Operative` on `rg-madhatlabs-hidden-pim`, I tried querying `authorizationresources` in Resource Graph Explorer, which still came back empty even after changing the scope. Switching to Azure CLI and running `az role assignment list --resource-group rg-madhatlabs-hidden-pim` hit the ARM control plane directly at that exact resource group path, pulled the permissions list right away, and revealed the over-provisioned `Owner` account along with the final flag in the `description` field.


<img width="1807" height="877" alt="RBAC88" src="https://github.com/user-attachments/assets/7990eada-4303-4ea2-a927-3afa0a0abd7a" />




## What broke / what surprised me
- **Two-stage PIM activation:** Activating `madhat-operatives-pim` under **Groups** didn't immediately reveal the hidden resource group. I had to check**My roles -> Azure resources** afterwards to spot and activate the second-tier `Operative` roles (`rg-madhatlabs-rbac` and `rg-madhatlabs-hidden-pim`) that the group unlocked.
- **Resource Graph failing silently:** Even after activating `Operative` on `rg-madhatlabs-hidden-pim`, Resource Graph Explorer returned zero results with no error message. ARG evaluates queries at subscription or management group scope and silently strips anything you don't have visibility over. Azure CLI worked immediately because targeting `--resource-group rg-madhatlabs-hidden-pim` queries the live ARM endpoint directly at that specific path.
- **Orphaned permissions don't clean themselves up:** Deleting an identity in Entra ID doesn't automatically remove its Azure RBAC assignments in ARM. Those bindings stay behind as raw GUIDs (`Unknown` / blank `principalName`) until someone actively audits and removes them.
- **No single tool shows the whole picture:** Portal CSV exports miss group members and can hide orphans, while CLI and Resource Graph only reflect active assignments and miss PIM eligibility. You need to combine all four methods to run a proper audit.

## Findings and recommendations

**Key Findings**
- **Redundant standing `Owner` roles:** A single account held repeated `Owner` assignments across the subscription and child resources, creating a wide blast radius if compromised.
- **Orphaned role assignment:** A deleted Entra ID account still had an active RBAC assignment lingering on `rg-madhatlabs-prod-cus`.
- **Unwanted account in RBAC scope:** PIM assignment export on `rg-madhatlabs-rbac` surfaced an unwanted account (`delete`) that should not have access.
- **Hidden over-provisioned `Owner`:** An over-provisioned account held standing `Owner` permissions on the hidden `rg-madhatlabs-hidden-pim` resource group.
- **Group membership blind spots:** Standard RBAC exports list group names without expanding their members, making it easy for over-privileged access to hide inside static or dynamic Entra groups.

**Recommendations**
- **Enforce least privilege and remove redundant Owners:** Strip unnecessary standing `Owner` assignments across subscriptions and resource groups, replacing them with narrowly scoped built-in or custom roles.
- **Move standing privileged access into PIM:** Convert permanent `Owner` and high-privilege roles to time-bound, just-in-time eligible assignments with MFA, justification, and approval where appropriate.
- **Schedule automated orphan sweeps:** Run recurring Azure CLI or KQL checks to detect and purge role assignments tied to deleted Entra ID principals (`Identity not found` / null `principalName`).
- **Run recurring access reviews (including groups):** Audit both direct assignments and the members inside privileged security/dynamic groups on a regular cadence so permissions don't quietly accumulate.
- **Audit both active and eligible access:** Pair ARM checks (CLI / Resource Graph) with PIM exports (`Get-AzRoleEligibilitySchedule` and `Get-AzRoleAssignmentSchedule` in PowerShell, plus PIM Resource audit logs) so eligible privilege isn't missed.
