## Title

Server-Side Template Injection (SSTI) via First Name Field in Registration Welcome Email on Glovo Platform.

## Affected URL

https://onboarding.pwnedbox.site/index.php

## Description

A Server-Side Template Injection (SSTI) vulnerability was identified in the user registration flow of the Glovo onboarding application. User-supplied input provided in the first name field is passed directly into a server-side email template and evaluated before rendering and delivery.

Submitting the mathematical template expression `{{7*7}}` in the first name field causes the template engine to evaluate it to `49` in the rendered welcome email (such as in the email subject `49, welcome to Glovo!` and greeting `Hi 49,`), confirming server-side template code execution.

## Steps to Reproduce

1. Navigate to the registration page at `https://onboarding.pwnedbox.site/index.php`.
2. Enter the SSTI probe payload `{{7*7}}` into the first name field and complete the remaining registration details.
3. Submit the registration form to trigger the welcome email template rendering.
4. Inspect the rendered welcome email output and observe that `{{7*7}}` is evaluated to `49` (for example, in the subject line `49, welcome to Glovo!` and body `Hi 49,`).

## POC

<img width="1175" height="603" alt="image" src="https://github.com/user-attachments/assets/86fa3675-f3dd-4d51-ab78-20e5739f91da" />


## Impact

1. Arbitrary server-side template evaluation, which in vulnerable template engines can escalate to Remote Code Execution (RCE) on the backend server.
2. Potential access to sensitive environment variables, application secrets, configuration files, or internal services via template context traversal.
3. Injection of arbitrary attacker-controlled content into outgoing transactional emails or application responses.

## Remediation

1. Never concatenate or interpolate raw, untrusted user input directly into server-side template strings or template source files; pass untrusted values strictly as bound context variables to a safe template engine.
2. Validate and sanitize registration fields (such as first name) against expected character sets and length limits before processing.
3. Run the templating and mail-sending service within a sandboxed, least-privileged environment with restricted filesystem and network access.
