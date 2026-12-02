# Website Scam Investigation & Threat Analysis

## Project Overview

This project documents a practical cybersecurity investigation into suspicious websites and their associated domains.

The investigation used Open-Source Intelligence (OSINT), DNS enumeration, threat intelligence platforms and HTTP analysis to examine domain infrastructure, subdomains and website behaviour.

The practical work was conducted using Kali Linux.

## Investigation Objectives

- Investigate suspicious website domains.
- Identify associated subdomains.
- Examine DNS records and nameservers.
- Analyse domain reputation using VirusTotal.
- Inspect HTTP responses and headers.
- Investigate SSL/TLS and certificate transparency records.
- Document findings and potential security indicators.

## Domains Investigated

- `eghduej.com`
- `play.eghduej.com`
- `newbalala.com`
- `play.newbalala.com`
- `plays.newbalala.com`
- `api.newbalala.com`
- `ascdn.newbalala.com`
- `bzapi.newbalala.com`
- `asiacdnstatic.com`

## Tools Used

| Tool | Purpose |
|---|---|
| Kali Linux | Investigation environment |
| VirusTotal | Domain reputation analysis |
| WHOIS | Domain registration information |
| DIG | DNS enumeration |
| cURL | HTTP/HTTPS investigation |
| crt.sh | Certificate transparency lookup |

## Investigation Activities

### 1. Domain Investigation
Collected available registration information, including registrar, creation date, expiry date and nameservers.

### 2. DNS Enumeration
Used DIG to investigate:
- A records
- AAAA records
- NS records
- CNAME records
- TXT records

### 3. Subdomain Investigation
Identified and examined related subdomains associated with the investigated domains.

### 4. Threat Intelligence
Used VirusTotal to review domain detection results and security classifications.

### 5. HTTP Analysis
Used cURL to inspect HTTP responses, server behaviour and access restrictions.

### 6. SSL/TLS and Certificate Transparency
Attempted HTTPS connectivity and investigated certificate transparency records using crt.sh.

## Key Findings

- Several related subdomains were identified under newbalala.com.
- Some domains received limited VirusTotal detections.
- Different HTTP responses were observed, including 200, 403 and 404.
- asiacdnstatic.com returned no A, AAAA, CNAME or TXT records during testing.
- An HTTPS connection to asiacdnstatic.com could not be established because DNS resolution failed.
- Certificate transparency queries returned different results, including an empty JSON response and an HTTP 404 response.

## Important Security Note

VirusTotal detections, DNS failures and HTTP error responses are indicators for further investigation. They do not independently prove that a domain is malicious.

All findings in this project are based on observations collected during testing.

## Skills Demonstrated

- Open-Source Intelligence (OSINT)
- DNS Enumeration
- Domain Investigation
- Subdomain Discovery
- Threat Intelligence
- VirusTotal Analysis
- HTTP Header Analysis
- SSL/TLS Investigation
- Evidence Documentation
- Security Assessment

## Learning Outcome

This project improved my practical understanding of how cybersecurity analysts investigate suspicious websites, examine domain infrastructure, interpret technical indicators and document security findings.

## Disclaimer

This project was conducted for educational and defensive cybersecurity purposes. The investigation focused on publicly accessible information and non-invasive technical checks.

No unauthorised access or exploitation was performed.
