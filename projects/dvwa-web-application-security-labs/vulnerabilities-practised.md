# DVWA Topics Practised

This document lists the vulnerability areas covered during guided DVWA lab exercises.

| Topic | What the exercise helped me understand |
|---|---|
| Brute Force | How repeated login attempts can target weak authentication controls. |
| SQL Injection | How unsafe handling of user input can affect database queries. |
| Blind SQL Injection | How application responses or behaviour can reveal information without displaying query results directly. |
| Reflected XSS | How untrusted input may be returned in a page response and interpreted by a browser. |
| Stored XSS | How unsafe stored input may affect users who later view the content. |
| DOM-based XSS | How client-side JavaScript handling of untrusted data can create browser-side risks. |
| File Inclusion | How unsafe file path handling can expose or include unintended files. |
| Command Injection | How unsafe use of operating-system commands with user input can create risks. |
| File Upload | How weak upload validation and handling can expose an application to malicious files. |
| CSRF | How a browser's authenticated state can be abused when an application does not adequately protect state-changing actions. |

## Learning Reminder

The purpose of these exercises was to understand the vulnerability concepts, observe application behaviour in a deliberately vulnerable lab, and learn why secure input handling, authentication controls, output encoding, and request protections matter.

All practice was limited to the local DVWA training environment.
