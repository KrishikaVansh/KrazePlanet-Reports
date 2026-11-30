## Title

User Enumeration via Contact Import and Invite Flow on Coinbase Platform.

## Affected URL

https://coinbase.pwnedbox.site/

## Description

A User Enumeration vulnerability was identified in the "Invite Friends" contact import functionality on the Coinbase platform. When one or more email addresses are submitted, the application returns a results table disclosing per-address account status.

Specifically, registered email addresses (such as `bitcoiner@gmail.com`) display "Already a Coinbase user", whereas unregistered email addresses (such as `asd@gmail.com`) display "Invite sent". This explicit status disclosure allows an attacker to bulk-probe email addresses and confirm which ones have existing Coinbase accounts.

## Steps to Reproduce

1. Navigate to the Invite Friends contact import interface at `https://coinbase.pwnedbox.site/`.
2. Enter target email addresses (one per line) into the "Email Addresses" text area and click "Import Contacts & Invite".
3. Inspect the resulting table to observe "Already a Coinbase user" for existing accounts versus "Invite sent" for non-registered addresses.
4. Repeat with candidate email addresses (such as `bitcoiner@gmail.com`, `trader@gmail.com`, `investor@gmail.com`, or arbitrary addresses) to enumerate registered users.

## POC
<img width="949" height="822" alt="image" src="https://github.com/user-attachments/assets/94b120b9-80b5-4b6d-b0db-1b5b3578f4b8" />
<img width="929" height="819" alt="image" src="https://github.com/user-attachments/assets/91666abd-9fad-43b1-8622-b174b7c50000" />

## Impact

1. Bulk enumeration of valid registered email addresses on the platform.
2. Facilitation of targeted phishing, spear-phishing, credential stuffing, or account-targeting attacks against confirmed users.
3. Exposure of account existence information through contact lookup functionality.

## Remediation

1. Avoid returning explicit per-address account existence statuses (such as "Already a Coinbase user") in contact import or invite responses; return uniform invite-processed messaging instead.
2. Enforce rate limiting, batch-size caps, and anti-abuse controls on contact import and invite endpoints to prevent bulk probing.
3. Ensure contact discovery features respect user privacy settings and do not expose account registration status to arbitrary callers.
