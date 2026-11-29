## Title

Local File Inclusion (LFI) via Unsanitized `file` Parameter Exposing `/etc/passwd` on Archive Platform.

## Affected URL

https://archive.pwnedbox.site/?file=1.jpg

## Description

A Local File Inclusion (LFI) vulnerability was identified in the file retrieval endpoint (`?file=`) of the Archive platform. User-supplied input passed to the `file` query parameter is read directly from the server's local filesystem and returned in the HTTP response without proper validation, sanitization, or path restriction.

By supplying an arbitrary local file path (such as `/etc/passwd`) instead of an intended file like `1.jpg`, an attacker can read sensitive system files directly from the server.

## Steps to Reproduce

1. Navigate to the target application file endpoint: `https://archive.pwnedbox.site/?file=1.jpg`.
2. Replace the `file` parameter value with a sensitive local file path, such as `/etc/passwd` (`https://archive.pwnedbox.site/?file=/etc/passwd`).
3. Load the crafted URL in the browser.
4. Observe that the contents of `/etc/passwd` are returned directly in the response body.

## POC

<img width="658" height="486" alt="image" src="https://github.com/user-attachments/assets/6252daba-0e01-4890-bac2-f629ac988839" />


## Impact

1. Unauthorized disclosure of sensitive system, user, and application configuration files from the underlying server.
2. Potential escalation to Remote Code Execution (RCE) if combined with log poisoning, PHP wrappers, or writable file inclusion vectors.
3. Increased reconnaissance surface for attackers targeting the host environment.

## Remediation

1. Avoid passing raw user-supplied values from the `file` parameter directly to filesystem read or inclusion functions.
2. Enforce a strict allowlist of permitted filenames or map identifiers to fixed internal paths on the server.
3. Resolve and canonicalize paths (`realpath()`) and verify that the resulting path resides strictly within an intended, non-sensitive storage directory before serving files.
