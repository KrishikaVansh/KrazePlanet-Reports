## Title

Race Condition Allowing Multiple Survey Credit Redemptions on Slack Billing Clone Platform.

## Affected URL

https://race-condition.pwnedbox.site/survey.php

## Description

A Race Condition vulnerability was identified in the survey completion and credit reward workflow (`survey.php`) of the Slack billing clone platform. When multiple survey completion or reward claim requests are submitted concurrently for the same account/session, the application processes multiple claims before recording completion state or updating the user's credit balance.

As a result, a single user can receive survey credit rewards multiple times (e.g., eleven separate $100 survey credits totaling $1,100 in credits), bypassing intended single-claim or quota restrictions.

## Steps to Reproduce

1. Log in to the target application and navigate to the billing/credits section (`https://race-condition.pwnedbox.site/survey.php`).
2. Capture a valid survey completion or credit claim request in an intercepting proxy (such as Burp Suite).
3. Add multiple copies of the request to a repeater group and send them concurrently using parallel group execution.
4. Check the billing history and credit balance to observe multiple "Survey completed" entries (`Credited $100` each) and an inflated total credit balance (`$1,100`).

## POC

<img width="970" height="1210" alt="image" src="https://github.com/user-attachments/assets/d08cb3a6-3b91-489a-887a-854517000f08" />


## Impact

1. Unauthorized inflation of account credits or promotional balances by claiming survey rewards multiple times.
2. Financial or promotional integrity impact on reward and credit-granting workflows.
3. State inconsistency in reward redemption tracking under concurrent requests.

## Remediation

1. Enforce atomic database state updates and transactional locking (such as row-level locks, unique constraints per user/survey ID, or atomic conditional updates) when verifying survey eligibility and crediting balances.
2. Perform survey completion checks, mark the reward as redeemed, and credit the account balance inside a single serialized transaction.
3. Implement server-side idempotency keys and rate limiting on reward and survey submission endpoints to block duplicate concurrent redemptions.
