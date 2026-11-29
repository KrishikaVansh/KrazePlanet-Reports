## Title

Race Condition Allowing Folder Creation Quota Bypass on Dust Platform.

## Affected URL

https://duststaff.pwnedbox.site/login.php

## Description

A Race Condition vulnerability was identified in the folder creation workflow within restricted spaces (such as Engineering Space -> Folders) on the Dust platform. Concurrent folder creation requests submitted simultaneously bypass intended folder creation limits or quota checks before state updates are committed.

As a result, multiple folders can be created concurrently (e.g., 19 items/folders created in the space), bypassing intended folder creation limits under race conditions.

## Steps to Reproduce

1. Sign in to the application (`https://duststaff.pwnedbox.site/login.php`) and navigate to a space's Folders section.
2. Capture a folder creation request in an intercepting proxy (such as Burp Suite).
3. Add multiple copies of the folder creation request to a repeater group and send them concurrently using parallel group execution.
4. Refresh or view the Folders list and observe that multiple folders were created simultaneously, bypassing intended creation limits.

## POC

<img width="1087" height="1111" alt="image" src="https://github.com/user-attachments/assets/6cd87da0-2734-4aec-9de9-336a7c716036" />

## Impact

1. Bypassing intended folder creation limits or quotas within workspaces/spaces.
2. Resource/item proliferation and state inconsistency in folder management under concurrent requests.
3. Potential quota or limit enforcement bypass across similar resource-creation endpoints.

## Remediation

1. Enforce atomic quota/limit checks and transactional locking (such as row-level locks or atomic conditional checks) when creating folders within a space.
2. Validate folder count limits and persist the new folder inside a single serialized transaction.
3. Implement server-side rate limiting and idempotency controls on resource creation endpoints.
