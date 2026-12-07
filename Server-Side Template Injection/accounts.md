## Title

Server-Side Template Injection (SSTI) via Display Name Field in Account Update Notification Email on Uber Platform.

## Affected URL

https://accounts.pwnedbox.site/index.php

## Description

A Server-Side Template Injection (SSTI) vulnerability was identified in the account settings display name update functionality on the Uber application. User-supplied input submitted via the "Display Name" field is interpolated or evaluated inside a server-side notification email template before rendering and delivery.

Entering the template expression `{{7*'77777'}}` into the Display Name field evaluates to `544439` in both the profile summary card and the rendered account update notification email (for example, `Name: 544439` and `Hi 544439,`), confirming server-side template expression evaluation.

## Steps to Reproduce

1. Navigate to the account settings page at `https://accounts.pwnedbox.site/index.php`.
2. Enter the SSTI payload `{{7*'77777'}}` into the "Display Name" input field.
3. Click "Save changes" to update the display name and trigger the account update notification email.
4. Inspect the rendered notification email preview and profile display to confirm that `{{7*'77777'}}` evaluated to `544439`.

## POC

<img width="1493" height="1218" alt="image" src="https://github.com/user-attachments/assets/e5f2719c-1b15-43b4-9a53-2c2ca34e7e7d" />

## Impact

1. Arbitrary server-side template evaluation, which in vulnerable templating engines can escalate to Remote Code Execution (RCE) on the backend infrastructure.
2. Potential disclosure of sensitive environment variables, application secrets, configuration data, or internal context via template object traversal.
3. Injection of attacker-controlled evaluated output into user-facing profile views and outbound account notification emails.

## Remediation

1. Do not concatenate or interpolate untrusted user input directly into template strings or template source files; pass display names strictly as bound context variables to a safe template engine.
2. Validate and sanitize display name inputs against expected length and character constraints prior to storage and rendering.
3. Execute template rendering and email dispatch processes under least-privileged permissions with restricted filesystem and network access.
