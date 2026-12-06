## Title

Cross-Site Request Forgery (CSRF) Allowing Unauthorized Account Email Change on NeoBank Platform.

## Affected URL

https://preferences.pwnedbox.site/index.php?action=settings

## Description

A Cross-Site Request Forgery (CSRF) vulnerability was identified in the email update functionality of the NeoBank account settings endpoint. State-changing email update requests rely on the victim's active session cookie without validating anti-CSRF tokens or enforcing strict cross-site request protections.

When an authenticated victim (`john` / `john@gmail.com`) visits or triggers an attacker-generated CSRF payload (`https://csrf.krazeplanet.com//api/get.php?id=91c4cddfbe09b28ac34185b61`) crafted from an attacker account (`kri` / `kri@gmail.com`) setting `kri1@gmail.com`, the victim's account email is modified to `kri1@gmail.com` (`?action=settings&updated=1`).

## Steps to Reproduce

1. Register or sign in with an attacker account (`kri` / `kri@gmail.com`) on `https://preferences.pwnedbox.site/index.php?action=register` and navigate to `index.php?action=settings` to capture/generate the email update CSRF POC targeting `kri1@gmail.com` (`https://csrf.krazeplanet.com//api/get.php?id=91c4cddfbe09b28ac34185b61`).
2. Register or sign in as the victim user (`john` / `john@gmail.com`) on `https://preferences.pwnedbox.site/`.
3. Have the authenticated victim visit or trigger the CSRF POC link while their session is active.
4. Observe that the victim's email address on the Account Settings page (`index.php?action=settings&updated=1`) is updated to `kri1@gmail.com` without re-authentication or CSRF token verification.

## POC
<img width="1273" height="1075" alt="image" src="https://github.com/user-attachments/assets/aad0154a-0890-42d3-8343-6a41ea1c0201" />
<img width="688" height="774" alt="image" src="https://github.com/user-attachments/assets/ecd2a4f2-7cd1-4a5c-99a2-43244a85a19c" />
<img width="762" height="784" alt="image" src="https://github.com/user-attachments/assets/9bbb79b7-8ca7-466b-92e5-f9a41c22e76f" />
<img width="1655" height="871" alt="image" src="https://github.com/user-attachments/assets/d157ce59-c8c6-429e-ac62-27d5152ab157" />

## Impact

1. Unauthorized modification of a victim's email address on a financial/banking application (`NeoBank`), enabling account takeover via password-reset flows or locking the victim out of email notifications and account recovery.
2. Execution of sensitive state-changing actions cross-origin without explicit user consent.
3. Potential chaining with other unauthenticated cross-site requests if similar account settings endpoints lack anti-CSRF controls.

## Remediation

1. Implement cryptographically strong, unpredictable anti-CSRF tokens per session or request and validate them server-side on all state-changing operations, including email updates.
2. Require re-authentication or out-of-band confirmation (such as verifying the new and/or old email address) before committing email changes, and set session cookies with `HttpOnly`, `Secure`, and `SameSite` (`Lax` or `Strict`) attributes.
3. Enforce `Origin` and `Referer` header validation alongside anti-CSRF tokens as defense-in-depth.
