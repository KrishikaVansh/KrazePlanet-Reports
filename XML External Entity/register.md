## Title

XML External Entity (XXE) Injection Allowing Local File Read via Vault Item Creation on SecureVault Platform.

## Affected URL

https://register.pwnedbox.site/index.php

## Description

An XML External Entity (XXE) injection vulnerability was identified in the vault item creation endpoint (`POST /index.php` with `Content-Type: application/xml`) of the SecureVault application. The backend XML parser processes external entity declarations (`<!DOCTYPE ... [ <!ENTITY ... SYSTEM ...> ]>`) without disabling external entities or DTD processing.

By defining an external entity (`<!ENTITY payload SYSTEM "file:///etc/passwd">`) and referencing `&payload;` inside the `<site>` element of the `<vault_item>` XML payload, the server resolves the local `/etc/passwd` file and echoes its contents inside the JSON response .

## Steps to Reproduce

1. Open SecureVault at `https://register.pwnedbox.site/index.php` and capture or inspect a `POST /index.php` request used when adding a vault item in Burp Suite.
2. Set `Content-Type: application/xml` and submit an XML body defining an external entity pointing to `/etc/passwd` and referencing `&payload;` inside `<site>`:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE foo [ <!ENTITY payload SYSTEM "file:///etc/passwd"> ]>
<vault_item>
  <site>&payload;</site>
  <url>fj</url>
  <username>jfjk</username>
  <password>kmj2</password>
  <category>Websites</category>
</vault_item>
```
3.Send the request via Burp Repeater and inspect the JSON response.Observe that the contents of /etc/passwd are returned inside item.site in the response.

## POC (Proof of Concept)
<img width="1024" height="579" alt="image" src="https://github.com/user-attachments/assets/ecdcdba5-6722-492d-994c-3619b01ef36d" />

<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->

##Impact
Unauthorized disclosure of sensitive local files on the backend server (such as /etc/passwd, application source code, configuration files, credentials, or environment secrets).

Potential Server-Side Request Forgery (SSRF) against internal services, cloud metadata endpoints, or internal network hosts if external URI schemes are permitted.

Denial of service (such as Billion Laughs / entity expansion attacks) or further compromise depending on parser configuration and backend privileges.

##Remediation
Disable external entities, external DTDs, and DTD processing in the XML parser configuration (for example, disabling LIBXML_DTDLOAD / LIBXML_NOENT or setting equivalent secure parser flags).

Where XML input is not strictly required, prefer safer structured formats such as JSON with strict schema validation.

Run the application under a least-privileged user account with restricted filesystem and network access.
