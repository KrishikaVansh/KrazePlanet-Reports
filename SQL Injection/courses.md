## Title

Time-Based Blind SQL Injection via `id` Parameter on Riverview Institute Course Catalog Platform.

## Affected URL

https://courses.pwnedbox.site/?id=1

## Description

A Time-Based Blind SQL Injection vulnerability was identified in the `id` query parameter (`GET /?id=`) of the Riverview Institute Course Catalog application. User-supplied input passed through the `id` parameter is concatenated or evaluated within a backend SQL query without proper parameterization or input sanitization.

By injecting a conditional time-delay payload (`1'XOR(94102*if(now()=sysdate(),sleep(10),0))XOR'Z`), the database evaluates the condition and triggers a deliberate ~10-second response delay (`cfOrig;dur=10188` in `Server-Timing`), confirming that arbitrary SQL expressions are executed on the backend database.

## Steps to Reproduce

1. Navigate to the course catalog endpoint at `https://courses.pwnedbox.site/?id=1` or intercept a `GET /?id=` request in Burp Suite.
2. Inject a time-based SQL injection payload into the `id` parameter, such as `1'XOR(94102*if(now()=sysdate(),sleep(10),0))XOR'Z`.
3. Send the request via browser or Burp Repeater and observe the response timing.
4. Confirm that the server response is delayed by approximately 10 seconds when the condition evaluates to true, indicating time-based blind SQL injection.

## POC

<img width="1729" height="834" alt="image" src="https://github.com/user-attachments/assets/7a2939ef-862b-477c-9959-73ab88290171" />

## Impact

1. Extraction of sensitive database contents (such as user data, credentials, or internal records) character by character using time-based blind inference techniques.
2. Potential authentication bypass, data modification, or further database compromise depending on backend database privileges and query structure.
3. Increased server load or denial-of-service risk if time-delay functions (`sleep()`) are abused repeatedly.

## Remediation

1. Use parameterized queries (prepared statements) for all database queries handling the `id` parameter so user input is strictly treated as data rather than executable SQL.
2. Validate and enforce expected data types (such as strictly integer course IDs) on the server side before querying the database.
3. Apply principle of least privilege to the database account used by the web application and restrict access to functions/tables not required by the application.
