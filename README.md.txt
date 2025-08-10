# Brute Force Attack Simulation – OWASP Bricks

## Overview
This project demonstrates a brute force attack on the OWASP Bricks vulnerable web application in a controlled lab environment.

## Tools Used
- Burp Suite Intruder
- Kali Linux
- Custom Wordlist

## Steps
1. Set up OWASP Bricks on localhost.
2. Identified the login page endpoint.
3. Configured Burp Suite Intruder with payload positions for username and password.
4. Ran attack using custom wordlist to identify valid credentials.

## Findings
- Weak password policy allowed easy credential guessing.
- Lack of account lockout mechanism.

## Recommendations
- Implement CAPTCHA
- Add account lockout after multiple failed attempts
- Enforce strong password policies

## Screenshots
![Burp Suite Intruder](screenshots/bricks_intruder.png)
![Attack Results](screenshots/bricks_results.png)
