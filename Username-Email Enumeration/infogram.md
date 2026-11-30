## Title

User Enumeration via Password Reset Flow on Infogram Platform.

## Affected URL

https://infogram.pwnedbox.site/

## Description

A User Enumeration vulnerability was identified in the password reset functionality of the Infogram platform. Submitting an email address triggers differential responses depending on whether an associated account exists in the system.

Non-existent or unmatched email addresses return an explicit error banner ("No account with that email address found."), whereas existing or matched email addresses return a confirmation banner indicating that a reset link will be sent ("If that email address exists in our system, we will send a password reset link to your inbox."). This allows an attacker to probe candidate email addresses and confirm valid accounts.

## Steps to Reproduce

1. Navigate to the password reset page at `https://infogram.pwnedbox.site/`.
2. Enter a candidate email address into the "Email Address" input field and click "Send Reset Link".
3. Observe that non-existent addresses display "No account with that email address found.", while valid accounts display the reset confirmation message.
4. Compare responses across candidate email addresses (such as `designer@infogram.com`, `marketer@infogram.com`, `admin@infogram.com`, or arbitrary test inputs) to enumerate valid accounts.

## POC
<img width="458" height="615" alt="image" src="https://github.com/user-attachments/assets/6d27a4e1-271f-4412-bdfb-e4ca774bd585" />
<img width="453" height="660" alt="image" src="https://github.com/user-attachments/assets/163cb698-cd82-430e-a584-71eae1401ec0" />


## Impact

1. Enumeration of valid user and administrative email addresses (such as `admin@infogram.com`) on the platform.
2. Facilitation of targeted phishing, credential stuffing, or brute-force attacks against confirmed accounts.
3. Exposure of account existence information without authentication.

## Remediation

1. Return a single, uniform response regardless of whether the submitted email address exists in the database (for example, "If that email address exists in our system, we will send a password reset link to your inbox.").
2. Keep application logic, UI messaging, and response timing consistent across valid and invalid inputs to prevent user enumeration.
3. Implement rate limiting and CAPTCHA or bot protections on password reset endpoints to mitigate automated account probing.
