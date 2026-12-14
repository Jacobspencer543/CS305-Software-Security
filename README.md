# CS 305 Software Security: Artemis Financial

This repository holds my Practices for Secure Software Report for Artemis Financial, completed in Project Two. It shows how I refactored the company's code base to add a SHA-256 checksum feature and secure communication over HTTPS.

## Client and Software Requirements

Artemis Financial is a consulting company that builds individualized financial plans for its customers, covering savings, retirement, investments, and insurance. Its web application handles sensitive personal and financial data, so Artemis wanted its software reviewed for security flaws and updated to protect that data. In Project One, I ran a vulnerability assessment on the company's REST service code base. In Project Two, I refactored the ssl-server code base so data is verified with a checksum and sent over an encrypted connection.

## What I Did Well

I combined a manual code review with an automated static scan, which gave me a fuller picture than either one alone. The manual review caught problems like hardcoded database credentials, unencrypted connections, missing input validation, error handling that leaked internal details, and endpoints with no authentication. The OWASP dependency-check caught known vulnerabilities in outdated libraries like Spring, Tomcat, Jackson, and SnakeYAML. Coding securely matters because one flaw can expose customer data, and for a financial company that means lost trust, lost clients, and possible legal penalties under laws like the Gramm-Leach-Bliley Act. Good security protects a company's reputation and revenue, and it costs far less to build in early than to fix after a breach.

## Challenges and Helpful Parts

The most challenging part was reading the dependency-check report. It listed hundreds of vulnerabilities, and I had to sort out which ones were real risks to the application and which were duplicates across libraries. The tool also broke when its vulnerability data sources changed, so I had to update the plugin before it would run. The most helpful part was the manual review, since it made me look at the code the way an attacker would.

## Increasing Layers of Security

I added layers of security by enabling HTTPS with a self-signed certificate generated through Java Keytool, adding a SHA-256 checksum to verify data integrity, and recommending AES-256 for encrypting archived files. In the future, I would keep using the OWASP dependency-check along with manual code reviews, and I would use the vulnerability assessment process flow diagram to work through each area of security. To choose mitigation techniques, I would look at how severe each vulnerability is, how easily it could be exploited, and whether an updated library or a code change would fix it.

## Keeping the Code Functional and Secure

After refactoring, I compiled and ran the application to confirm it started without errors and served the checksum page over https://localhost:8443. I checked the SHA-256 output against a separate hashing tool to confirm it was correct. I then ran the dependency-check again on the refactored code. Every vulnerability it found came from the original Spring Boot framework, not from my changes, since the code I added only used libraries the project already had. That confirmed I didn't introduce any new vulnerabilities.

## Resources, Tools, and Practices

The tools I'll keep using are the OWASP dependency-check Maven plugin, Java Keytool, Java's MessageDigest class for hashing, and Eclipse for building and testing. The OWASP Top Ten and the CVE database were useful for understanding what each vulnerability meant. Practices I'll carry forward include validating input, keeping credentials out of source code, keeping dependencies updated, and rescanning after every change.

## What I Would Show Employers

I would show employers this report as proof that I can find vulnerabilities in an existing code base, explain them in plain terms to a client, and fix them without breaking the application. It shows I can work with encryption, certificates, and hashing, and that I can use static testing tools as part of a secure development process.
