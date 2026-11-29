## Title

Race Condition Allowing Multiple Flag Submissions and Point Inflation on Hacker101 CTF Clone Platform.

## Affected URL

https://dropper.pwnedbox.site/login.php

## Description

A Race Condition vulnerability was identified in the CTF flag submission workflow on the Hacker101 CTF clone platform. When multiple flag submission requests for the same challenge flag are sent concurrently under an authenticated player session, multiple requests are accepted and credited before the completion state for that flag is locked or recorded as claimed.

As a result, a single flag can be credited multiple times (e.g., `10 / 1` completions with a "Race Triggered" indicator and inflated point progress), bypassing single-redemption constraints per flag.

## Steps to Reproduce

1. Log in to the target application (`https://dropper.pwnedbox.site/login.php`) and navigate to the flag submission interface.
2. Capture a valid flag submission request (such as submitting `FLAG^a1b2c3d4e5f6g7h8^`) with an active session in an intercepting proxy (such as Burp Suite).
3. Add multiple copies of the flag submission request to a repeater group and send them concurrently using parallel group execution.
4. Observe that multiple submissions succeed concurrently, inflating completion counts (`10 / 1`) and points for a single flag.

## POC

<img width="1058" height="831" alt="image" src="https://github.com/user-attachments/assets/2ab04573-a229-45dc-ab5e-6c0413dd543e" />

## Impact

1. Unauthorized inflation of challenge completion counts, points, and invitation progress by claiming a single flag multiple times.
2. Integrity bypass in scoring, leaderboards, and progression tracking under concurrent requests.
3. State inconsistency when recording solved flags per user/challenge.

## Remediation

1. Enforce atomic database state updates and transactional locking (such as row-level locks, unique constraints on `(player_id, flag_id)`, or atomic conditional updates) when recording flag submissions and awarding points.
2. Check whether a flag has already been claimed by the user and mark it as claimed inside a single serialized transaction before incrementing points or completion counters.
3. Implement server-side idempotency and rate limiting on flag submission endpoints to prevent duplicate concurrent redemptions.
