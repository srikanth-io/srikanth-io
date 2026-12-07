<p align="center">
  <img src="./assets/terminal.svg" width="860" alt="Terminal showing an nmap-style scan of Srikanth Sankar: backend in C# and .NET 9, frontend in Angular and React, data in SQL Server, MongoDB, Redis and RabbitMQ, appsec with Burp Suite and Nmap. Verdict: builds it, then tries to break it, then fixes it.">
</p>

## Assessment report: srikanth-io

**Target:** Srikanth Sankar, Full Stack Developer at SwiftAnt, Bengaluru.<br>
**Scope:** one developer who also does authorized web application penetration testing.<br>
**Method:** read what he ships, then try to break it.

| ID | Finding | Severity | Status |
|---|---|---|---|
| SS-01 | Ships production web and mobile apps for insurance and logistics clients. Six so far. | High | Confirmed |
| SS-02 | Tests the same kind of apps for broken access control, SQL injection and XSS with Burp Suite and Nmap. | High | Confirmed |
| SS-03 | Writes the VAPT report, then sits with the developers and retests the fix. | Medium | Confirmed |
| SS-04 | Published a peer-reviewed paper: Virtual Top Try-On Using Deep Learning (ISJEM, 2023). | Medium | [Confirmed](https://doi.org/10.55041/ISJEM00806) |
| SS-05 | Cisco CyberOps Associate. | Info | In progress |
| SS-06 | Repository list is empty. | Low | Fix in progress, see below |

## Remediation plan

**ClaimGuard** is what fills this account next: an insurance claims platform in .NET 9 and Angular. The `main` branch is built the secure way, with a threat model, security checks in CI, and my own pentest report against it. Every feature goes in through a pull request.

## Stack

| Layer | Tools |
|---|---|
| Back end | C#, .NET 9, ASP.NET Core Web API, microservices, event-driven architecture |
| Front end | Angular, React, Next.js, React Native, TypeScript |
| Data and messaging | SQL Server, MongoDB, Redis, RabbitMQ, Elasticsearch |
| Cloud and tools | Azure, Docker, Git |
| Security | Burp Suite, Nmap, OWASP Top 10, VAPT reporting |

## Rules of engagement

- Authorized testing only.
- No client names, URLs or findings live in this account. Everything security-related here targets my own code.
- Found a bug in one of my repos? Open an issue. I will thank you and write the fix.

## Contact

[LinkedIn](https://www.linkedin.com/in/srikanth-io/)
