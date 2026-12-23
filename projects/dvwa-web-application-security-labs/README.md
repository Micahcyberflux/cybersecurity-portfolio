# DVWA Web Application Security Labs

## Project Overview

This project documents guided practical exercises completed using the Damn Vulnerable Web Application (DVWA), an intentionally vulnerable application designed for security training.

The lab was hosted locally in a Kali Linux virtual machine. I used the exercises to understand common web application weaknesses and practise inspecting requests and responses with Burp Suite and OWASP ZAP.

**Project type:** Guided learning and lab practice  
**Environment:** Local DVWA instance on Kali Linux  
**Browser:** Firefox  
**Tools:** Burp Suite and OWASP ZAP

## Lab Setup

The local application was accessed at:

`http://192.168.56.104/dvwa-latest/`

The proxy tools used in the lab were:
- Burp Suite: `127.0.0.1:8080`
- OWASP ZAP: `127.0.0.1:8081`

These addresses refer to the local lab configuration used during practice.

## Topics Practised

- Brute Force (medium and high security levels)
- SQL Injection
- Blind SQL Injection
- Reflected Cross-Site Scripting (XSS)
- Stored XSS
- DOM-based XSS
- File Inclusion
- Command Injection
- File Upload
- Cross-Site Request Forgery (CSRF)

## Tools and What I Learned

### Burp Suite

Used as an intercepting proxy to observe and work with browser HTTP requests and responses during the DVWA exercises.

### OWASP ZAP

Used as a web application security testing proxy to inspect application traffic and practise security testing workflows.

## Learning Outcomes

Through these exercises, I practised:
- Understanding how browser requests reach a web application.
- Reading HTTP request and response components.
- Recognising common web vulnerability patterns.
- Observing how application behaviour changes with different security levels.
- Using an intercepting proxy in a controlled lab.
- Thinking about defensive fixes and secure development.

## Important Note

These were guided exercises against an intentionally vulnerable local training application. They were not tests against a real organisation, production website, or client system. This project demonstrates learning and practice, not professional penetration-testing experience.

## Evidence

Screenshots and detailed exercise notes may be added after review and redaction.
