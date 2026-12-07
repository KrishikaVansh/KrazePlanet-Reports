## Title

Server-Side Request Forgery (SSRF) Allowing Local File Read via `url` Parameter on LinkSnap Platform.

## Affected URL

https://capture.pwnedbox.site/

## Description

A Server-Side Request Forgery (SSRF) vulnerability was identified in the link preview / URL unfurling functionality ("Generate Preview") of the LinkSnap application. User-supplied input submitted in the `url` parameter during a `POST /` request (`generate=1`) is passed directly to a server-side URL fetcher without protocol allowlisting or scheme restrictions.

Submitting a `file://` URI such as `file:///etc/passwd` in the `url` parameter causes the backend server to read the local `/etc/passwd` file and return its contents inside the raw response section.

## Steps to Reproduce

1. Navigate to the Compose view on `https://capture.pwnedbox.site/` or intercept a `POST /` preview request in Burp Suite.
2. Set the `url` parameter to `file:///etc/passwd` along with `generate=1`.
3. Send the request (or click "Generate Preview") and inspect the server response.
4. Observe that the contents of `/etc/passwd` are returned under the raw response preview.

## POC

<img width="1897" height="1066" alt="image" src="https://github.com/user-attachments/assets/876612c3-c20c-4c2a-b071-06ca8a4fe4be" />


## Impact

1. Unauthorized reading of sensitive local files on the backend server (such as `/etc/passwd`, configuration files, credentials, or application source code) via unsupported URL schemes like `file://`.
2. Potential probing or interaction with internal services, metadata endpoints, or internal network hosts reachable from the server.
3. Exposure of system and application secrets that could lead to further compromise of the backend environment.

## Remediation

1. Enforce a strict protocol allowlist permitting only `https://` (and `http://` only if explicitly required) and block dangerous schemes such as `file://`, `gopher://`, `dict://`, and `ftp://`.
2. Validate and resolve destination hosts server-side, blocking loopback, link-local, cloud metadata, and private/internal IP ranges before initiating requests.
3. Run the URL unfurling and preview service within an isolated, least-privileged network segment and filesystem context with no access to sensitive local files or internal management endpoints.
