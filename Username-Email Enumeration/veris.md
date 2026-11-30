## Title

User Enumeration via Login Error Messaging on Veris Authentication Platform.

## Affected URL

https://veris.pwnedbox.site/

## Description

A User Enumeration vulnerability was identified in the login authentication flow on the Veris platform. Submitting a non-existent username returns an explicit error message ("User not exist"), whereas submitting a valid username (such as `user1`, `user2`, or `admin`) does not return that non-existence error and proceeds through standard credential validation.

This differential response allows an attacker to probe candidate usernames and confirm which accounts exist on the platform prior to attempting password guessing or credential stuffing.

## Steps to Reproduce

1. Navigate to the login page at `https://veris.pwnedbox.site/`.
2. Enter a non-existent username into the "Username" field along with any password and click "Login".
3. Observe the explicit error banner stating "User not exist".
4. Test valid usernames (such as `user1`, `user2`, or `admin`) and compare the responses to confirm valid account existence.

## POC

<img width="899" height="892" alt="image" src="https://github.com/user-attachments/assets/a2aace3c-5092-4d6e-8ba4-d224e34fec90" />


## Impact

1. Enumeration of valid user and administrative usernames (such as `admin`, `user1`, or `user2`) on the authentication platform.
2. Facilitation of targeted brute-force, password-spraying, or credential-stuffing attacks against confirmed accounts.
3. Disclosure of account existence information without prior authentication.

## Remediation

1. Return a uniform, generic authentication failure message for invalid login attempts regardless of whether the username exists (for example, "Invalid username or password.").
2. Ensure response status codes, error messages, and authentication processing times remain consistent across existing and non-existing usernames.
3. Implement rate limiting, account lockout or progressive delays, and CAPTCHA or bot protections on login endpoints to mitigate automated account enumeration and brute-force attacks.
