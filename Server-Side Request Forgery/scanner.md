## Title

Server-Side Request Forgery (SSRF) Allowing Local File Read via Health Check Endpoint on PulseOps Platform.

## Affected URL

https://scanner.pwnedbox.site

## Description

A Server-Side Request Forgery (SSRF) vulnerability was identified in the health check functionality ("Run Health Check") on the Services page of the PulseOps application. User-supplied input submitted via the "Service Endpoint URL" field is fetched by the backend server without enforcing strict protocol allowlists or blocking local file schemes.

Entering `file:///etc/passwd` in the Service Endpoint URL input and triggering the health check causes the server to read `/etc/passwd` and display its contents directly in the Result panel (`0.3ms`).

## Steps to Reproduce

1. Navigate to the Services section on `https://scanner.pwnedbox.site`.
2. Locate the "Run Health Check" panel and enter `file:///etc/passwd` into the "Service Endpoint URL" field.
3. Click "Check Now" to execute the health check request from the server.
4. Inspect the "Result" output box and observe that the contents of `/etc/passwd` are returned.

## POC

<img width="892" height="957" alt="image" src="https://github.com/user-attachments/assets/04ce398d-0987-4101-89fe-391c17688372" />


## Impact

1. Unauthorized disclosure of sensitive local files on the backend server (such as `/etc/passwd`, configuration files, credentials, or application secrets) via unsupported schemes like `file://`.
2. Potential probing or interaction with internal services, cloud metadata endpoints, or internal network hosts reachable from the cluster.
3. Exposure of system and infrastructure details that can aid further exploitation or lateral movement.

## Remediation

1. Enforce a strict protocol allowlist permitting only `https://` (and `http://` only if explicitly required) while explicitly blocking schemes such as `file://`, `gopher://`, `dict://`, and `ftp://`.
2. Resolve and validate destination addresses server-side before making requests, blocking loopback, link-local, cloud metadata, and private/internal IP ranges.
3. Run the health check service within an isolated, least-privileged network segment and filesystem context with no access to sensitive local files or internal management services.
