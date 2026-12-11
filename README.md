# PortSwigger Web Security Academy — lab write-ups

60 PortSwigger Web Security Academy lab walkthroughs plus one set of Android fundamentals notes, written up as PDF notes while working through the material. Each PortSwigger PDF shows the lab, the approach, the payloads used and the result.

The folders are named after the day a batch was captured (`sunday`, `monday`, `day5`...). The index below is grouped by vulnerability class instead, so it reads in the order the Academy teaches the topics.

## Contents

| Topic | Labs | Folder |
| --- | --- | --- |
| SQL injection | 10 | `monday`, `sunday` |
| OS command injection | 4 | `monday` |
| Authentication | 5 | `tuesday` |
| Access control and IDOR | 9 | `Day three` |
| Broken access control, path traversal and file upload | 8 | `Day 4` |
| File upload and SSRF | 7 | `day5` |
| Cross-site scripting (XSS) | 4 | `day6_` |
| CSRF and DOM XSS | 6 | `day7` |
| CSRF, CORS and stored XSS | 7 | `sturday` |
| Mobile (additional notes) | 1 | `Mobile Pentesting` |

## SQL injection

- [1.7.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/sunday/1.7.pdf) — SQL injection attack, listing the database contents on non-Oracle databases
- [1.8.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/sunday/1.8.pdf) — SQL injection attack, querying the database type and version on MySQL and Microsoft
- [1.9.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/sunday/1.9.pdf) — SQL injection attack, querying the database type and version on Oracle
- [lab1.1.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/sunday/lab1.1.pdf) — SQL injection vulnerability allowing login bypass
- [lab1.2.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/sunday/lab1.2.pdf) — SQL injection vulnerability in WHERE clause allowing retrieval of hidden data
- [lab1.3.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/sunday/lab1.3.pdf) — SQL injection UNION attack, determining the number of columns returned by the query
- [lab1.4.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/sunday/lab1.4.pdf) — SQL injection UNION attack, finding a column containing text
- [lab1.5.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/sunday/lab1.5.pdf) — SQL injection UNION attack, retrieving data from other tables
- [lab1.6.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/sunday/lab1.6.pdf) — SQL injection UNION attack, retrieving multiple values in a single column
- [2.5.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/monday/2.5.pdf) — SQL injection attack, querying the database type and version on MySQL and Microsoft

## OS command injection

- [2.1.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/monday/2.1.pdf) — OS command injection, simple case
- [2.2.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/monday/2.2.pdf) — Blind OS command injection with time delays
- [2.3.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/monday/2.3.pdf) — Blind OS command injection with output redirection
- [2.4.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/monday/2.4.pdf) — Blind OS command injection with out-of-band interaction

## Authentication

- [1st lab - mohamed elgendy.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/tuesday/1st%20lab%20-%20mohamed%20elgendy.pdf) — lab-username-enumeration-via-different-responses
- [2nd lab - mohamed elgendy.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/tuesday/2nd%20lab%20-%20mohamed%20elgendy.pdf) — lab-username-enumeration-via-subtly-differentresponses
- [3rd lab - mohamed elgendy.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/tuesday/3rd%20lab%20-%20mohamed%20elgendy.pdf) — authentication/multi-factor/lab-2fa-simple-bypass
- [4th lab - mohamed elgendy.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/tuesday/4th%20lab%20-%20mohamed%20elgendy.pdf) — lab-2fa-broken-logic
- [5th lab - mohamed elgendy.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/tuesday/5th%20lab%20-%20mohamed%20elgendy.pdf) — lab-password-reset-broken-logic+

## Access control and IDOR

- [lab1 mohamed elgendy.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/Day%20three/lab1%20mohamed%20elgendy.pdf) — Username Enumeration via Response Timing
- [lab2 mohamed elgendy.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/Day%20three/lab2%20mohamed%20elgendy.pdf) — access-control/lab-unprotected-admin-functionality
- [lab3 mohamed elgendy.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/Day%20three/lab3%20mohamed%20elgendy.pdf) — access-control/lab-unprotected-admin-functionality-withunpredictable-url
- [lab4 mohamed elgendy.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/Day%20three/lab4%20mohamed%20elgendy.pdf) — access-control/lab-user-role-controlled-by-request-parameter
- [lab5 mohamed elgendy.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/Day%20three/lab5%20mohamed%20elgendy.pdf) — access-control/lab-user-id-controlled-by-request-parameter
- [lab6 mohamed elgendy.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/Day%20three/lab6%20mohamed%20elgendy.pdf) — User-id-controlled-by-request
- [lab7 mohamed elgendy.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/Day%20three/lab7%20mohamed%20elgendy.pdf) — User-id-controlled-by-request-parameter-with-data-leakage-inredirect
- [lab8 mohamed elgendy.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/Day%20three/lab8%20mohamed%20elgendy.pdf) — User-id-controlled-by-request-parameter-with-password-disclosure
- [lab9 mohamed elgendy.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/Day%20three/lab9%20mohamed%20elgendy.pdf) — Insecure-direct-object-references

## Broken access control, path traversal and file upload

- [lab - 1.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/Day%204/lab%20-%201.pdf) — User Role Modification via Profile Update
- [lab -2.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/Day%204/lab%20-2.pdf) — File path traversal, simple case
- [lab3.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/Day%204/lab3.pdf) — File path traversal, traversal sequences blocked with absolute path bypass
- [lab4.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/Day%204/lab4.pdf) — File path traversal, traversal sequences stripped non-recursively
- [lab5.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/Day%204/lab5.pdf) — File path traversal, traversal sequences stripped with superfluous URLdecode
- [lab6.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/Day%204/lab6.pdf) — File path traversal, validate file extension with null byte bypass
- [lab7.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/Day%204/lab7.pdf) — File path traversal, validate start of path
- [lab8.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/Day%204/lab8.pdf) — Remote code execution via web shell upload

## File upload and SSRF

- [lab1.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/day5/lab1.pdf) — Remote code execution via web shell upload
- [lab2.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/day5/lab2.pdf) — Web shell upload via extension blacklist bypass
- [lab3.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/day5/lab3.pdf) — Web shell upload via path traversal
- [lab4.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/day5/lab4.pdf) — Web shell upload via Content-Type restriction bypass
- [lab5.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/day5/lab5.pdf) — Remote code execution via web shell upload
- [lab6.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/day5/lab6.pdf) — Basic SSRF against the local server
- [lab7.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/day5/lab7.pdf) — Basic SSRF against a backend system

## Cross-site scripting (XSS)

- [lab1-xss.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/day6_/lab1-xss.pdf) — Reflected XSS into HTML context with nothing encoded
- [lab2-xss.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/day6_/lab2-xss.pdf) — Stored XSS into HTML context with nothing encoded
- [lab3-xss.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/day6_/lab3-xss.pdf) — Stored XSS into HTML context with nothing encoded
- [lab4-xss.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/day6_/lab4-xss.pdf) — Reflected XSS into a JavaScript string with angle brackets HTML encoded

## CSRF and DOM XSS

- [lab1-csrf.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/day7/lab1-csrf.pdf) — CSRF vulnerability with no defenses
- [lab2-csrf.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/day7/lab2-csrf.pdf) — CSRF where token validation depends on token being present
- [lab3-csrf.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/day7/lab3-csrf.pdf) — CSRF where token validation depends on request method
- [lab4-csrf.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/day7/lab4-csrf.pdf) — CSRF where token is not tied to user session
- [lab5-DOM Xss.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/day7/lab5-DOM%20Xss.pdf) — DOM XSS in document.write sink using source location.search
- [lab6-DOM XSS.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/day7/lab6-DOM%20XSS.pdf) — DOM XSS in innerHTML sink using source location.search

## CSRF, CORS and stored XSS

- [lab 1.2.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/sturday/lab%201.2.pdf) — CSRF with broken Referer validation
- [lab 1.4.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/sturday/lab%201.4.pdf) — CORS vulnerability with trusted null origin
- [lab1.1.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/sturday/lab1.1.pdf) — CSRF where Referer validation depends on header being present
- [lab1.3.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/sturday/lab1.3.pdf) — CORS vulnerability with basic origin reflection
- [lab1.5.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/sturday/lab1.5.pdf) — CORS vulnerability with trusted insecure protocols
- [lab2.1.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/sturday/lab2.1.pdf) — Stored Cross-Site Scripting (Stored XSS)
- [lab2.2.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/sturday/lab2.2.pdf) — Stored Cross-Site Scripting (Stored XSS)

## Mobile (additional notes)

- [android_task-1.pdf](https://github.com/ElgendyMan/portswigger-writeups/blob/main/Mobile%20Pentesting/android_task-1.pdf) — Android fundamentals notes, part one: the platform, its kernel and runtime (course task, not a PortSwigger lab)

---

Written by Mohamed Elgendy. Screenshots are from labs hosted by PortSwigger, used here as study notes.
