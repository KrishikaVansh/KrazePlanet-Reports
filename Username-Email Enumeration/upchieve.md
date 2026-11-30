## Title

User Enumeration via Inconsistent Password Reset Responses on UPchieve Platform.

## Affected URL

https://upchieve.pwnedbox.site/

## Description

A User Enumeration vulnerability was identified in the password reset functionality of the UPchieve platform. Although the application displays a generic confirmation message stating that a reset link will be sent if the email address exists, submitting certain inputs or non-matching identifiers triggers an explicit error response ("No account with that id found.").

This inconsistent error handling leaks account or identifier existence information, allowing an attacker to probe and enumerate valid accounts or IDs on the platform.

## Steps to Reproduce

1. Navigate to the password reset page at `https://upchieve.pwnedbox.site/`.
2. Submit an email address or identifier into the "Email Address" field and click "Send Reset Link".
3. Observe the generic confirmation banner ("If that email address exists in our system, we will send a password reset link to your inbox.") versus the explicit error banner ("No account with that id found.") returned for non-existent or unmatched inputs.
4. Compare responses across candidate email addresses (such as `student@upchieve.org`, `tutor@upchieve.org`, `admin@upchieve.org`, or arbitrary test inputs) to infer account existence.

## POC

<img width="472" height="746" alt="image" src="https://github.com/user-attachments/assets/19cde050-a8e5-4434-9312-093970604ad6" />
<img width="453" height="724" alt="image" src="https://github.com/user-attachments/assets/1a617165-889f-4c44-91d0-c448dd3bcab4" />

## Impact

1. Enumeration of valid user, tutor, or administrative accounts and identifiers on the platform.
2. Facilitation of targeted phishing, credential stuffing, or brute-force attacks against confirmed accounts.
3. Exposure of account existence information without authentication.

## Remediation

1. Ensure all password reset and lookup requests return a single, uniform message and status code regardless of whether an account or ID exists (for example, "If an account matches your request, instructions have been sent.").
2. Keep application logic, error messages, and response times uniform across valid and invalid inputs to prevent side-channel or error-based enumeration.
3. Implement rate limiting and CAPTCHA or bot protections on password reset endpoints to block automated enumeration attempts.
