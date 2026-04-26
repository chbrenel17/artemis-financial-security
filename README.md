# Artemis Financial Security - Spring Boot

## Overview
This project demonstrates implementing secure communication, checksum validation, and vulnerability analysis in a Java Spring Boot application. It was developed for Artemis Financial to improve application security and protect sensitive data.

## Features
- HTTPS secure communication using SSL certificate
- SHA-256 checksum generation for data integrity
- Vulnerability scanning using OWASP dependency-check
- Refactored code following secure coding practices

## Technologies Used
- Java
- Spring Boot
- Maven
- OWASP Dependency-Check
- Java Keytool

## Reflection

Artemis Financial is a consulting company that develops financial plans for clients. The company needed to improve the security of its web application, specifically by securing data transmission and verifying data integrity.

In this project, I identified vulnerabilities and implemented security improvements. I analyzed dependency-check results and learned how third-party libraries can introduce risks. This showed me why secure coding is important, especially when handling sensitive financial data.

One of the most challenging parts was distinguishing between real vulnerabilities and false positives. This helped me better understand how to interpret security reports instead of relying on them blindly.

I increased security by enabling HTTPS, implementing SHA-256 hashing, and using OWASP dependency-check. These layers of security help protect the application and improve reliability.

To ensure the application was functional and secure, I tested it after each change. I verified that the `/hash` endpoint worked correctly and confirmed that HTTPS was properly configured. I also reran dependency-check to ensure no new vulnerabilities were introduced.

This project demonstrates my ability to implement secure communication, apply cryptographic techniques, and analyze software vulnerabilities. It highlights skills that are relevant for real-world software development.

## How to Run

```bash
mvn spring-boot:run

## Author
Brenel Charles
Github: https://github.com/chbrenel17
