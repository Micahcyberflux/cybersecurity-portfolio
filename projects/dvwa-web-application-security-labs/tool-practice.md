# Burp Suite and OWASP ZAP Practice

## Burp Suite

Burp Suite was used as an intercepting proxy in the local DVWA lab.

- Proxy listener used during practice: `127.0.0.1:8080`
- Learning focus: observing browser requests and server responses, understanding request methods and parameters, and practising controlled changes to lab traffic.

## OWASP ZAP

OWASP ZAP was used to explore the local application and practise web security testing workflows.

- Proxy listener used during practice: `127.0.0.1:8081`
- Learning focus: viewing the site tree, inspecting HTTP messages, understanding alerts, and learning how automated and manual testing workflows differ.

## What I learned

An intercepting proxy helps make the HTTP communication between a browser and an application visible. Requests can contain methods, paths, headers, cookies, and parameters; responses contain status codes, headers, and content.

Automated scanner alerts need review. An alert is a signal to investigate, not automatic proof of exploitability. Manual verification, scope awareness, and accurate reporting are essential.

## Lab-only reminder

The addresses and ports in this document refer to the local lab setup. They are not public targets. Testing should only be performed against systems where permission has been granted.
