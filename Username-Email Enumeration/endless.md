## Title

User Enumeration via Password Reset Flow on DirectAdmin Control Panel Platform.

## Affected URL

https://endless.pwnedbox.site/

## Description

A User Enumeration vulnerability was identified in the password reset request functionality on the DirectAdmin Control Panel interface. Submitting a valid existing username triggers a green confirmation banner indicating that a password reset code has been sent (and even discloses a reset code value such as `53d96133` in the UI response), whereas non-existent or unmatched usernames do not trigger the same reset code dispatch confirmation.

This differential response allows an attacker to probe candidate usernames and confirm valid accounts on the control panel.

## Steps to Reproduce

1. Navigate to the password reset page at `https://endless.pwnedbox.site/`.
2. Enter a candidate username into the "Username" field and click "Request Password Reset".
3. Observe that valid existing usernames return a confirmation banner stating a password reset code was sent, while invalid/non-existent usernames do not confirm reset code issuance.
4. Compare responses across candidate usernames (such as `codermak`, `admin`, `developer`, or arbitrary test usernames) to enumerate valid accounts.

## POC

<img width="444" height="646" alt="image" src="https://github.com/user-attachments/assets/0705cf9e-060b-4d72-88e7-ed6245a3ec16" />
<img width="452" height="627" alt="image" src="https://github.com/user-attachments/assets/25513999-78dc-42ff-8899-11e93e354bd4" />

## Impact

1. Enumeration of valid user and administrative usernames (such as `admin`, `developer`, or `codermak`) on the control panel.
2. Facilitation of targeted brute-force, credential-stuffing, or phishing attacks against confirmed accounts.
3. Exposure of account existence information without authentication.

## Remediation

1. Return a uniform, generic response regardless of whether the submitted username exists in the system, without disclosing reset token/code values in the UI response.
2. Keep application behavior and response timing consistent across existing and non-existing usernames to prevent user enumeration.
3. Implement rate limiting and CAPTCHA or bot protections on password reset endpoints to mitigate automated account probing.
