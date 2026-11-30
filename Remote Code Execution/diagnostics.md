## Title

Remote Code Execution (RCE) via Arbitrary Command Execution in Remote Command Runner on NexusForge Platform.

## Affected URL

https://diagnostics.pwnedbox.site/

## Description

A Remote Code Execution (RCE) vulnerability was identified in the "Remote Command Runner" functionality (`Commands`) of the NexusForge platform. User-supplied commands entered into the command input field are executed directly on the target infrastructure node (`NODE-01.PROD`) and streamed back in the output panel without proper authorization boundaries, command restriction, or safe execution controls.

Submitting arbitrary operating system commands (such as `cat /etc/passwd`) executes on the underlying server and returns sensitive system output directly to the user interface.

## Steps to Reproduce

1. Navigate to the NexusForge platform at `https://diagnostics.pwnedbox.site/` and open the "Remote Command Runner" (`Commands`) view.
2. Enter an arbitrary system command (such as `cat /etc/passwd`) into the COMMAND input field.
3. Click "Execute" to run the command on the target node (`NODE-01.PROD`).
4. Observe that the command output is returned and displayed in the output console (`OUTPUT — NODE-01.PROD`).

## POC

<img width="1683" height="788" alt="image" src="https://github.com/user-attachments/assets/53f03c6d-9d9d-40de-9498-f9d51ac61103" />

## Impact

1. Arbitrary operating system command execution on infrastructure nodes (`NODE-01.PROD`), leading to full compromise of the underlying host or application environment.
2. Unauthorized access to sensitive system files, configuration data, environment variables, and credentials stored on the server.
3. Potential lateral movement across connected infrastructure nodes or disruption of operational services.

## Remediation

1. Restrict command execution functionality strictly to authorized administrative roles with multi-factor authentication and audit logging.
2. Replace arbitrary shell/command execution with hardened, non-shell APIs or a strict allowlist of pre-approved, parameterized diagnostic actions.
3. Run diagnostic processes under least-privileged user accounts with network/filesystem sandboxing and input validation.
