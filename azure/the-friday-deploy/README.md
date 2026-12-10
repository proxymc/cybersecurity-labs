# THE FRIDAY DEPLOY
## Reviewing a new notification service deployed by an intern before production promotion.

## Scenario
The intern shipped a new notification service Friday at 4:57 PM, ignoring the unwritten “No Deploy Fridays” rule. My job is to review the deployment against the production compute stack to discover any security weaknesses before it ships.

## Environment
Live multi-user Azure training tenant, Operative (Reader) access.

## Investigation


**STAGE 1 (The Where): I opened the deployed Function App from its resource group and scanned the Overview blade. Checking the app's stack, I noticed it communicates with the rest of the platform from a completely different region—and even a different country. Cross-region compute next to same-region storage is a costly misconfiguration: every invocation crosses region boundaries, introducing latency and triggering Azure data egress charges on every byte transferred back.

<img width="1816" height="243" alt="FRIDAT_DEPLOY2" src="https://github.com/user-attachments/assets/2d51f0b3-360e-4ea7-a15f-ab7a0bb76f8f" />




**STAGE 2 (The Who): Next, I checked how the app authenticates to its dependencies. Inspecting the Identity blade, I discovered that User Assigned Managed Identity is empty and System Assigned is turned off. Without a Managed Identity, any storage access relies on stored secrets in the configuration by default. Comparing this against the legitimate production Function App baseline, the production app attaches a User-Assigned Managed Identity paired with a scoped RBAC role assignment on the storage account—meaning there are zero credentials sitting in configuration to leak.

<img width="1655" height="269" alt="FRIDAY_DFEPLOY4" src="https://github.com/user-attachments/assets/81e5b3a7-efba-40bc-aab7-f62334c6afd8" />
<img width="1891" height="267" alt="FRIDAT_DEPLOY3" src="https://github.com/user-attachments/assets/1f6b3439-256f-4e2b-9934-c1be72f60118" />
<img width="1816" height="243" alt="FRIDAT_DEPLOY2" src="https://github.com/user-attachments/assets/4d693307-bfe3-4267-a6ae-f77414676653" />




**STAGE 3 (The Leak): I opened the storage account from the intern’s stack and clicked into Containers under Data Storage. Looking at the Anonymous access level column, one container was set to allow public access. Inside that container, I selected the deployment notes file, copied its blob URL from the Properties page, and pasted it into a private browser window. The file opened with no account, no token, and no sign-in required. Private data was sitting exposed to the open internet—an active security breach, not just a theoretical misconfiguration.

<img width="341" height="98" alt="FRIDAY_DEPLOY7" src="https://github.com/user-attachments/assets/ca891392-9616-46f3-bff2-7c9776533cd0" />
<img width="1910" height="752" alt="FRIDAY_DEPLOY6" src="https://github.com/user-attachments/assets/e57599db-48ec-45fc-97e8-fa8c6f6dfe2b" />
<img width="1901" height="389" alt="FRIDAY_DEPLOY5" src="https://github.com/user-attachments/assets/b1b8ec4f-bfd2-405c-b314-b9607106c088" />




**STAGE 4 (The Door): Returning to the intern’s Function App, I opened the Networking blade and checked Inbound access restrictions. Zero rules were configured, leaving the app set to Action: Allow, Source: Any, with unmatched traffic permitted. Because this service only runs scheduled background jobs, it has no legitimate reason to accept public inbound requests. Checking the production baseline confirmed how it should look: one explicit deny rule, which automatically flips Azure's unmatched traffic handling to an implicit deny and shuts the entire front door.

<img width="974" height="693" alt="FRIDAY_DEPLOY9" src="https://github.com/user-attachments/assets/46d26afc-2dea-42a0-ad3f-9e3800b503bf" />
<img width="993" height="636" alt="FRIDAY_DEPLOY8" src="https://github.com/user-attachments/assets/cfcd0586-a17f-4688-a3ac-99b6ce77af8d" />



**STAGE 5 (The Call): Four findings are on the board: wrong region, no managed identity, a public container, and an open front door. Ranking them by risk, active exposure beats hygiene gaps every time—closing the public container is the immediate priority for the security team today.


## What Broke / What Surprised Me
* **Implicit Secret Storage:** Leaving Managed Identity unconfigured quietly forces an app to fall back on stored secrets in App Settings. Even after fixing public container access, leaving keys in configuration means anyone with read access to app settings can reach the storage layer directly.
* **Azure Access Restriction Behavior:** With zero inbound rules configured, Azure App Service defaults to allowing all traffic (`Allow Any`), but adding a single rule flips unmatched traffic to an implicit deny. Side-by-side baseline comparison made it immediately clear how default settings compound into a critical exposure when pre-deployment checks are skipped.

---

## Recommendations

### Immediate (Today)
* **Close the public container:** Change the container's anonymous access level to **Private (no anonymous access)**, and disable public blob access at the storage account level so a single container toggle cannot expose data again.
* **Audit logs and rotate keys:** Inspect Storage Diagnostic Logs for unauthorized anonymous reads, and rotate the storage account access keys in case secrets were stored in App Settings.

### Next Sprint / PR
* **Attach a Managed Identity:** Enable a **User-Assigned Managed Identity** matching the production baseline, assign a least-privilege RBAC role scoped strictly to the storage account, and remove all connection strings from configuration.
* **Lock the front door:** Apply the production deny rule under Inbound access restrictions to trigger an implicit deny across all unmatched public traffic.
* **Redeploy to the primary region:** Move the Function App into the same Azure region as the rest of the tenant to eliminate cross-region latency and egress charges.

### Preventative Guardrails
* **Enforce Azure Policy:** Implement policy definitions to block public blob containers, cross-region

