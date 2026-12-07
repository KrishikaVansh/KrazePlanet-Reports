## Title

Server-Side Request Forgery (SSRF) Allowing Local File Read via `webhook_url` Parameter on PulsePay Platform.

## Affected URL

https://viewer.pwnedbox.site/

## Description

A Server-Side Request Forgery (SSRF) vulnerability was identified in the webhook test event functionality (`Send Test Event`) of the PulsePay application. User-supplied input submitted in the `webhook_url` parameter during a `POST /` request (`test_webhook=1`) is passed directly to a server-side URL/request handler without protocol allowlisting or scheme restrictions.

Submitting a `file://` URI such as `file:///etc/passwd` in `webhook_url` causes the backend server to read the local `/etc/passwd` file and return its contents inside the response preview.

## Steps to Reproduce

1. Navigate to the Webhooks section on `https://viewer.pwnedbox.site/` or intercept a `POST /` test event request in Burp Suite.
2. Set the `webhook_url` parameter to `file:///etc/passwd` along with `event_type=payment.received&test_webhook=1`.
3. Send the request (or click "Send Test Event") and inspect the server response.
4. Observe that the contents of `/etc/passwd` are returned in the response preview.

## POC

<img width="1894" height="1095" alt="image" src="https://github.com/user-attachments/assets/c635c56b-7928-46a0-a166-d16bbff3ed84" />

## Impact

1. Unauthorized reading of sensitive local files on the backend server (such as `/etc/passwd`, configuration files, credentials, or application source code) via unsupported URL schemes like `file://`.
2. Potential probing or interaction with internal services, metadata endpoints, or internal network hosts reachable from the server.
3. Exposure of system and application secrets that could lead to further compromise of the backend environment.

## Remediation

1. Enforce a strict protocol allowlist permitting only `https://` (and `http://` only if explicitly required) and block dangerous schemes such as `file://`, `gopher://`, `dict://`, and `ftp://`.
2. Validate and resolve destination hosts server-side, blocking loopback, link-local, cloud metadata, and private/internal IP ranges before initiating requests.
3. Run the webhook testing service within an isolated, least-privileged network segment and filesystem context with no access to sensitive local files or internal management endpoints.
