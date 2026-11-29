## Title

Local File Inclusion (LFI) via Unsanitized `page` Parameter Exposing `/etc/passwd` on ApexCorp Enterprise Portal.

## Affected URL

https://corporate.pwnedbox.site/?page=/etc/passwd

## Description

A Local File Inclusion (LFI) vulnerability was identified in the dynamic page-loading parameter (`?page=`) of the ApexCorp Enterprise Portal. User-supplied input provided via the `page` query parameter is passed directly to a local file read or inclusion handler without sufficient validation, sanitization, or path confinement.

Supplying an arbitrary local filesystem path (such as `/etc/passwd`) causes the server to retrieve and render the contents of the targeted local file directly within the portal page body.

## Steps to Reproduce

1. Navigate to the target application: `https://corporate.pwnedbox.site/`.
2. Supply `/etc/passwd` in the `page` query parameter (`https://corporate.pwnedbox.site/?page=/etc/passwd`).
3. Request or load the URL in the browser.
4. Observe that the contents of `/etc/passwd` are rendered directly within the main page section of the portal.

## POC

<img width="1024" height="373" alt="image" src="https://github.com/user-attachments/assets/dd711099-eef5-4315-b4bf-3a5ddceacefc" />


## Impact

1. Unauthorized disclosure of sensitive system, user, and application configuration files from the underlying server.
2. Potential escalation to Remote Code Execution (RCE) if combined with log poisoning, PHP wrappers, or writable file inclusion vectors.
3. Increased reconnaissance surface for attackers targeting the host environment.

## Remediation

1. Avoid passing raw user-supplied values from the `page` parameter directly to filesystem read or file inclusion routines.
2. Enforce a strict allowlist of permitted page identifiers or route keys mapped to fixed internal templates on the server.
3. Resolve and canonicalize paths (`realpath()`) and verify that the resulting path resides strictly within an intended, non-sensitive directory before reading or including files.
