# Day 3 · Lab 2 — Application Registrations

> Hands-on lab from the CyberAndChill SC-300 bootcamp (independent practice, not official Microsoft training).
> SC-300 domain: **Plan and implement workload identities**

## Objective
Register a single-tenant **public client** application, configure it for the device-code flow,
confirm that its only permission is delegated Microsoft Graph **User.Read**, and locate its
**service principal** (enterprise application) in the tenant.

## Environment
| Item | Value |
|---|---|
| Tenant | Nonproduction Entra test tenant (Security Defaults ON) |
| Configuring account | `SC300-Lab-Admin` with a temporary **Cloud Application Administrator** role |
| App registration | `SC300-Lab-Graph` (single tenant) |
| Credentials | None. Public client; no client secret or certificate |
| Cost | No Azure resources; no extra licenses |

## Key concepts
- **App registration (application object):** the app's global definition, including sign-in settings, redirect URIs and requested permissions.
- **Service principal (enterprise app):** the app's local identity in a tenant. Access, consent and sign-ins attach to it.
- Both share the same **Application (client) ID** but have **different Object IDs**.
- **Public client:** an app that can't keep a secret (desktop/CLI/mobile). It uses flows such as device code instead of a client secret.
- **Delegated permission:** the app acts *on behalf of a signed-in user*. **Application permission:** the app acts *as itself* with no user.

## Least-privilege approach
- Same temporary Cloud Application Administrator role as Lab 1, assigned by a separate Global Admin with a 12/20/2026 end date.
- Only delegated `User.Read`. No admin consent granted, no secrets, no directory-wide permissions.

## Steps and evidence

### 1. Register a single-tenant application
<img width="746" height="374" alt="image" src="https://github.com/user-attachments/assets/6ecbb3fb-f7d7-4e4a-9f48-71681b5e246d" />

*Figure 2.1 – Registering SC300-Lab-Graph as a single-tenant application with no redirect URI.*

### 2. Identify the application
<img width="755" height="328" alt="image" src="https://github.com/user-attachments/assets/09068151-5d30-463e-8853-cbfc3ea63327" />

*Figure 2.2 – App registration overview showing the Application (client) ID, Object ID and Directory (tenant) ID (redacted).*

### 3. Add the Mobile and desktop platform
<img width="782" height="298" alt="image" src="https://github.com/user-attachments/assets/e1f11e36-c2b6-4d9b-aa99-33ecc6021b05" />

*Figure 2.3 – Mobile and desktop applications platform with the native-client redirect URI.*

### 4. Enable public client flows
<img width="730" height="285" alt="image" src="https://github.com/user-attachments/assets/fe62abb8-9aed-4f0e-b394-7cfad347aeb6" />

*Figure 2.4 – Allow public client flows = Enabled, required for the device-code flow in Lab 3.*

### 5. Verify the delegated permission
<img width="730" height="325" alt="image" src="https://github.com/user-attachments/assets/ed52810f-6c6d-4a2a-b877-ab7ff5c37cdb" />

*Figure 2.5 – Only configured permission: Microsoft Graph User.Read (Delegated). Admin consent not granted.*

### 6. Confirm no credentials exist
<img width="746" height="294" alt="image" src="https://github.com/user-attachments/assets/dd6b1ba5-7f07-47d4-8bd9-c429d77bdee3" />

*Figure 2.6 – Certificates & secrets: no client secrets, certificates, or federated credentials.*

### 7. Find the service principal
<img width="755" height="410" alt="image" src="https://github.com/user-attachments/assets/f78f2e63-0312-4ffd-9ebb-3aef20dc52fb" />

*Figure 2.7 – Enterprise application for SC300-Lab-Graph. Same Application ID as the registration, different Object ID.*

## Validation checklist
- [ ] Exactly one SC300-Lab-Graph registration, single tenant
- [ ] Native redirect URI saved; public client flows enabled
- [ ] Only permission: Microsoft Graph User.Read (Delegated); no admin consent
- [ ] No client secret or certificate
- [ ] Enterprise app has the same Application ID and a different Object ID

## Findings / notes
- <Anything that differed from the guide, e.g. menu labels such as "Authentication (Preview)".>
- Lab 1 paused: Microsoft's hosted SAML Toolkit returned "Error 403 – This web app is stopped" on 12/13/2026. Lab 2 has no dependency on it.

## Cleanup / state after lab
- SC300-Lab-Graph is kept for Day 3 Lab 3.
- Temporary role: <removed on DATE / kept until DATE to finish Lab 1. Fill in what actually happened.>

## Skills demonstrated
App registration · application vs. service principal objects · public client / device-code configuration ·
delegated vs. application permissions · least-privilege permission design

## Redaction
Tenant IDs, object IDs, client IDs, request IDs, IP addresses and full UPNs are blurred in all screenshots.
In Figure 2.7, the Application ID is masked except for its last 4 characters, so the match with Figure 2.2 is still visible.
