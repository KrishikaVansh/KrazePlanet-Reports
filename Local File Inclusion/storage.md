## Title

Local File Inclusion (LFI) via `view_log` Parameter Exposing `/etc/passwd` on CMS Pro Platform.

## Affected URL

https://storage.pwnedbox.site/?view_log

## Description

A Local File Inclusion (LFI) vulnerability was identified in the log viewing functionality (`view_log`) of the CMS Pro platform. User-supplied input passed to the log parameter is used directly to read and render files from the server's local filesystem without proper path validation, sanitization, or directory restriction.

By supplying path traversal sequences or arbitrary filesystem paths (such as `/etc/passwd`), an attacker can read sensitive local files on the server and display their contents directly within the application interface.

## Steps to Reproduce

1. Navigate to the target application log viewer: `https://storage.pwnedbox.site/?view_log`.
2. Supply a local file path or traversal payload targeting `/etc/passwd` in the `view_log` parameter.
3. Submit or load the request in the browser.
4. Observe that the contents of `/etc/passwd` are returned and rendered under "Log File: /etc/passwd" within the page content area.

## POC

<img width="1357" height="1109" alt="image" src="https://github.com/user-attachments/assets/6a2ab8c3-afda-4a4f-9f0e-bd7a31c73ce8" />

## Impact

1. Unauthorized disclosure of sensitive system and configuration files from the underlying server (such as `/etc/passwd`, application configuration files, or credentials).
2. Potential escalation to Remote Code Execution (RCE) if combined with log poisoning, PHP wrappers, or writable file inclusion vectors.
3. Increased reconnaissance surface for attackers targeting the host environment.

## Remediation

1. Avoid passing raw user-supplied file paths directly to file-reading or inclusion functions.
2. Enforce a strict allowlist of permitted log file names or map identifiers to fixed internal paths on the server.
3. Resolve and canonicalize paths (`realpath()`) and verify that the resulting path resides strictly within an intended, non-sensitive log directory before reading.
