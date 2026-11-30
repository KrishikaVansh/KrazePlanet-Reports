## Title

User Enumeration via Add Email Address Flow on Weblate Platform.

## Affected URL

https://weblate.pwnedbox.site/index.php?action=account

## Description

A User Enumeration vulnerability was identified in the "Add Email Address" feature on the Weblate account settings page. Submitting an email address already associated with an existing account returns an explicit error message ("This email address is already in use."), whereas submitting an unused email address returns a success message ("Email address added successfully."). This differential response allows an attacker to verify whether target email addresses exist on the platform.

## Steps to Reproduce

1. Sign in to the Weblate application and navigate to `https://weblate.pwnedbox.site/index.php?action=account`.
2. Locate the "Add Email Address" section and enter a candidate email address into the input field.
3. Click "Add Email" and observe that an already-registered address triggers "This email address is already in use.", while an unassociated address triggers "Email address added successfully.".
4. Repeat with candidate addresses to identify existing accounts.

## POC

<img width="1319" height="1074" alt="image" src="https://github.com/user-attachments/assets/a784eaf0-e019-4362-befb-29b4640034dc" />
<img width="1417" height="1132" alt="image" src="https://github.com/user-attachments/assets/bdc82b22-9bbb-4d48-94d4-cda7845b0731" />


## Impact

1. Enumeration of valid registered email addresses on the platform.
2. Facilitation of targeted phishing, credential stuffing, or brute-force attempts against known accounts.
3. Disclosure of account existence information to authenticated users.

## Remediation

1. Avoid leaking whether an email address is already registered through distinct error versus success responses during email-association flows.
2. Require email verification before linking addresses and return uniform, non-disclosing status messaging.
3. Apply rate limiting on account email-modification endpoints to deter automated probing.
