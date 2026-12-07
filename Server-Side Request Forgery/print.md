## Title

Server-Side Request Forgery (SSRF) Allowing Local File Read via `url` Parameter on DocuGen Platform.

## Affected URL

https://print.pwnedbox.site/

## Description

A Server-Side Request Forgery (SSRF) vulnerability was identified in the external content fetch functionality ("Fetch & Preview") of the DocuGen application. User-supplied input submitted in the `url` parameter during a `POST /` request (`content_type=Company+Logo&url=...&fetch=1`) is processed on the server without enforcing protocol allowlists or blocking local/internal schemes.

Submitting a `file://` URI such as `file:///etc/passwd` in the `url` parameter causes the backend server to read the local `/etc/passwd` file and return its contents inside the raw response section.

## Steps to Reproduce

1. Navigate to the invoice editor on `https://print.pwnedbox.site/` or intercept a `POST /` external content fetch request in Burp Suite.
2. Set the `url` parameter to `file:///etc/passwd` along with `content_type=Company+Logo` and `fetch=1`.
3. Send the request (or click "Fetch & Preview") and inspect the server response.
4. Observe that the contents of `/etc/passwd` are returned inside the raw response preview.

## POC
<img width="1024" height="620" alt="image" src="https://github.com/user-attachments/assets/9082d864-37a2-473a-840b-3e8e9cae101a" />


## Impact

1. Unauthorized reading of sensitive local files on the backend server (such as `/etc/passwd`, configuration files, credentials, or application source code) via unsupported URL schemes like `file://`.
2. Potential probing or interaction with internal services, cloud metadata endpoints, or internal network hosts reachable from the server.
3. Exposure of system and application secrets that could lead to further compromise of the backend environment.

## Remediation

1. Enforce a strict protocol allowlist permitting only `https://` (and `http://` only if explicitly required) and block dangerous schemes such as `file://`, `gopher://`, `dict://`, and `ftp://`.
2. Validate and resolve destination hosts server-side, blocking loopback, link-local, cloud metadata, and private/internal IP ranges before initiating requests.
3. Run the external content fetching service within an isolated, least-privileged network segment and filesystem context with no access to sensitive local files or internal management endpoints.
