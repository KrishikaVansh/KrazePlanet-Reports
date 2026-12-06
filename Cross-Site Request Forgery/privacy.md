## Title

Cross-Site Request Forgery (CSRF) Allowing Unauthorized Account and Data Deletion on ShopZone Platform.

## Affected URL

https://privacy.pwnedbox.site/index.php?action=account

## Description

A Cross-Site Request Forgery (CSRF) vulnerability was identified in the account and data deletion functionality ("Delete My Account & Data") of the ShopZone platform. State-changing deletion requests rely on the authenticated user's session without anti-CSRF token validation or strict cross-site request protections.

When an authenticated victim (`john` / `john@gmail.com`) visits or triggers an attacker-generated CSRF payload (`https://csrf.krazeplanet.com//api/get.php?id=83e90e260d354b08b9304633f`), the victim's account and associated data are permanently deleted without explicit consent or re-authentication, causing subsequent sign-in attempts with the victim's credentials to fail ("Invalid email or password.").

## Steps to Reproduce

1. Create or sign in with an attacker account (`kri` / `kri@gmail.com`) on `https://privacy.pwnedbox.site/` and navigate to "My Account" (`index.php?action=account`) to inspect the "Delete My Account & Data" flow and generate the CSRF POC (`https://csrf.krazeplanet.com//api/get.php?id=83e90e260d354b08b9304633f`).
2. Create or sign in as the victim user (`john` / `john@gmail.com`) on `https://privacy.pwnedbox.site/`.
3. Have the authenticated victim visit or load the CSRF POC link while their session is active.
4. Attempt to sign in with the victim's credentials (`john@gmail.com`) and observe that the account has been deleted, returning "Invalid email or password.".

## POC

<img width="660" height="680" alt="image" src="https://github.com/user-attachments/assets/ea0fa12f-2916-4728-b001-f7d64ef58171" />
<img width="695" height="681" alt="image" src="https://github.com/user-attachments/assets/f75a116d-cfcb-49c6-be4a-2ef006d816bc" />
<img width="893" height="763" alt="image" src="https://github.com/user-attachments/assets/2df2c1ff-6e2a-4bd7-a868-12ea823e7fa1" />
<img width="733" height="693" alt="image" src="https://github.com/user-attachments/assets/360be23e-3a19-4581-bb0a-8d5507d4ec73" />
<img width="692" height="783" alt="image" src="https://github.com/user-attachments/assets/d3300300-03e3-42e6-a199-e3331eaddbc1" />

## Impact

1. Permanent, irreversible deletion of a victim's account, order history, saved addresses, and personal data on ShopZone without user consent.
2. Denial of service and account loss for affected users triggered via a malicious link or page.
3. Potential abuse against high-value accounts if similar destructive endpoints lack anti-CSRF defenses.

## Remediation

1. Implement per-session or per-request cryptographic anti-CSRF tokens and validate them server-side on all destructive and state-changing requests, including account deletion.
2. Require re-authentication (such as password verification) prior to permanent account and data deletion, and configure session cookies with `HttpOnly`, `Secure`, and appropriate `SameSite` (`Lax` or `Strict`) attributes.
3. Enforce `Origin` and `Referer` header verification alongside anti-CSRF tokens as defense-in-depth.
