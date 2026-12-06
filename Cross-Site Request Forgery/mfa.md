## Title

Cross-Site Request Forgery (CSRF) Allowing Unauthorized Two-Factor Authentication (2FA) Disablement on VaultX Platform.

## Affected URL

https://mfa.pwnedbox.site/index.php?action=security

## Description

A Cross-Site Request Forgery (CSRF) vulnerability was identified in the Two-Factor Authentication (TOTP) disablement functionality on the VaultX account security endpoint. State-changing requests to disable two-factor authentication rely on the authenticated user's active session without anti-CSRF token validation or strict cross-site request protections.

When an authenticated victim (`john` / `john@gmail.com`) visits or triggers an attacker-generated CSRF payload (`https://csrf.krazeplanet.com//api/get.php?id=5a797122ffedd3f41b71b92b0`), two-factor authentication is disabled on the victim's account without re-authentication or explicit consent.

## Steps to Reproduce

1. Create or sign in with an attacker account (`kri`) on `https://mfa.pwnedbox.site/` and navigate to "Security" (`index.php?action=security`) to inspect the "Disable Two-Factor Authentication" flow and generate the CSRF POC (`https://csrf.krazeplanet.com//api/get.php?id=5a797122ffedd3f41b71b92b0`).
2. Create or sign in as the victim user (`john` / `john@gmail.com`) on `https://mfa.pwnedbox.site/`.
3. Have the authenticated victim visit or load the CSRF POC link while their session is active.
4. Observe on the victim's Account Security page (`index.php?action=security`) that two-factor authentication is now disabled ("Two-factor authentication has been disabled for your account." and Authenticator App status shows "Disabled").

## POC
<img width="886" height="827" alt="image" src="https://github.com/user-attachments/assets/a7b28b97-1965-4d7c-b061-2bc681995346" />
<img width="855" height="744" alt="image" src="https://github.com/user-attachments/assets/9f380f75-d42e-43b7-8167-c7efefff7956" />
<img width="1624" height="914" alt="image" src="https://github.com/user-attachments/assets/e1bb176e-945f-44f5-ad30-5e00e1facb28" />


## Impact

1. Weakening or removal of two-factor authentication (TOTP) protection on a victim's wallet/trading account without user knowledge, lowering the barrier to subsequent account takeover.
2. Execution of critical security-configuration changes cross-origin without explicit user intent.
3. Potential abuse against user accounts and withdrawal/authorization workflows protected by 2FA.

## Remediation

1. Implement cryptographically strong, unpredictable anti-CSRF tokens per session or request and validate them server-side on all state-changing security actions, including disabling two-factor authentication.
2. Require re-authentication (such as password verification or a valid TOTP/recovery code) before disabling two-factor authentication, and configure session cookies with `HttpOnly`, `Secure`, and appropriate `SameSite` (`Lax` or `Strict`) attributes.
3. Enforce `Origin` and `Referer` header validation alongside anti-CSRF tokens as defense-in-depth.
