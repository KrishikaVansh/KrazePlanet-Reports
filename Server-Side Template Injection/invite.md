## Title

Server-Side Template Injection (SSTI) via Nickname Parameter in Smarty Invitation Email on Unikrn Platform.

## Affected URL

https://invite.pwnedbox.site/index.php

## Description

A Server-Side Template Injection (SSTI) vulnerability was identified in the `nickname` profile parameter used by the "Invite a Friend" email template rendering feature on the Unikrn application. User-supplied input provided in the `nickname` field is evaluated server-side by the Smarty template engine (`Smarty 3.1.29`) prior to rendering and sending the invitation email.

Submitting the Smarty expression `${7*77777}` in the `nickname` field causes the template engine to evaluate the expression to `544439` in both the rendered email subject (`$544439 has invited you to join Unikrn!`) and email body (`Your friend h j (known as $544439 on Unikrn)...`), confirming server-side template evaluation with potential escalation to Remote Code Execution (RCE).

## Steps to Reproduce

1. Navigate to `https://invite.pwnedbox.site/index.php` and set the `nickname` profile field to `${7*77777}`, then save the profile.
2. Under "Invite a Friend", enter a recipient email address in "Friend's Email" (such as `grasshopper43500780@draughtier.com`) and click "Send Invitation".
3. Inspect the rendered invitation email preview and observe that `${7*77777}` is evaluated to `544439` in the email subject and body.

## POC

<img width="875" height="733" alt="image" src="https://github.com/user-attachments/assets/0686183b-fb88-475e-9c4a-2f426d45558e" />


## Impact

1. Arbitrary server-side template evaluation in Smarty (`3.1.29`), which can escalate to Remote Code Execution (RCE) on the underlying application server.
2. Potential access to sensitive environment variables, application secrets, configuration files, or internal system resources via template evaluation.
3. Injection of attacker-controlled evaluated content into outbound invitation emails and user profile displays.

## Remediation

1. Never pass raw, untrusted user input (such as `nickname`) into dynamic template strings or template source files for server-side evaluation; pass values strictly as bound variables without template syntax execution.
2. Validate and restrict profile fields (such as `nickname`) against expected character sets and length limits, and upgrade/harden the Smarty template engine configuration (such as enabling security policies and restricting PHP/object access where applicable).
3. Run template rendering and mail-sending services under least-privileged execution contexts with restricted filesystem and network access.
