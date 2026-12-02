# Website Scam Investigation & Threat Analysis

![Platform](https://img.shields.io/badge/Platform-Kali%20Linux-blue)
![Focus](https://img.shields.io/badge/Focus-Cybersecurity%20%7C%20OSINT-red)
![Status](https://img.shields.io/badge/Status-Completed-success)

## Project Overview

This project documents a cybersecurity investigation into three domains associated with a reported suspicious online earning platform:

- `eghduej.com`
- `newbalala.com`
- `asiacdnstatic.com`

The investigation focused on collecting publicly available technical information, examining domain infrastructure, reviewing DNS records, identifying subdomains, analysing HTTP responses and checking domain reputation using VirusTotal.

The project demonstrates practical application of Open-Source Intelligence (OSINT), domain investigation and basic threat analysis using Kali Linux.

**Investigator:** Kelechi Happiness Uzoma  
**Investigation Period:** 1–2 December 2026  
**Environment:** Kali Linux

---

## Investigation Background

The investigation followed a report of an online earning platform requesting an initial payment of ₦4,900 and subsequently requesting another ₦25,000 before supposed earnings could be withdrawn.

These payment details are user-reported context and have not been independently verified through the technical investigation.

The objective was to examine the associated domains and document observable technical indicators.

## Objectives

- Investigate suspicious domains using publicly available information.
- Examine domain registration details.
- Perform DNS record analysis.
- Identify related subdomains.
- Inspect HTTP response codes and headers.
- Review domain reputation using VirusTotal.
- Examine available Certificate Transparency information.
- Document findings and investigation limitations.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Investigation environment |
| WHOIS | Domain registration research |
| dig | DNS record analysis |
| cURL | HTTP response and header inspection |
| VirusTotal | Domain reputation analysis |
| crt.sh | Certificate Transparency research |

---

## Domains Investigated

### 1. eghduej.com

**Findings:**

- VirusTotal: 0/93 detections reported.
- `play.eghduej.com`: 0/93 detections reported.
- DNS returned two IPv4 addresses:
  - `104.21.1.221`
  - `172.67.128.26`
- WHOIS lookup for the subdomain returned no matching registration information.
- HTTP request to the main domain returned HTTP/2 404.

**Assessment:**

The investigation collected DNS, reputation and HTTP response information. The zero-detection VirusTotal result does not guarantee that the domain is safe.

### 2. newbalala.com

**Domain registration:**

- Registrar: NameSilo, LLC
- Creation date: 13 May 2026
- Expiry date: 13 May 2027
- Nameservers:
  - `BRAELYN.NS.CLOUDFLARE.COM`
  - `MILAN.NS.CLOUDFLARE.COM`

**DNS addresses:**

- `104.21.50.82`
- `172.67.159.124`

**Subdomains identified:**

- `play.newbalala.com`
- `plays.newbalala.com`
- `api.newbalala.com`
- `ascdn.newbalala.com`
- `bzapi.newbalala.com`

**VirusTotal results:**

| Domain | Detections |
|---|---:|
| newbalala.com | 1/92 |
| play.newbalala.com | 1/92 |
| plays.newbalala.com | 1/92 |
| api.newbalala.com | 1/92 |
| ascdn.newbalala.com | 0/92 |
| bzapi.newbalala.com | 0/92 |

**HTTP investigation:**

| Subdomain | Response | Observation |
|---|---:|---|
| play.newbalala.com | 200 | Login page displayed |
| plays.newbalala.com | 403 | Alibaba OSS AccessDenied |
| ascdn.newbalala.com | 403 | Alibaba OSS AccessDenied |
| api.newbalala.com | 404 | Resource not found |
| bzapi.newbalala.com | 404 | Resource not found |

**Assessment:**

Multiple related subdomains were identified, with different HTTP responses and VirusTotal results. The one-vendor detections warrant further review but do not conclusively establish malicious activity.

### 3. asiacdnstatic.com

**DNS investigation:**

- Nameservers identified:
  - `angelina.ns.cloudflare.com`
  - `cash.ns.cloudflare.com`
- SOA information was returned.
- No A, AAAA, CNAME or TXT records were returned in the reported queries.

**HTTPS investigation:**

The command:

```bash
curl -I https://asiacdnstatic.com
```

returned:

```text
curl: (6) Could not resolve host: asiacdnstatic.com
```

**Certificate Transparency investigation:**

The first crt.sh request returned an empty JSON array:

```text
[]
```

A later request returned an HTML 404 error.

**Assessment:**

The domain did not return the requested DNS address records during testing. HTTPS testing could not proceed because hostname resolution failed. The available results do not establish whether the domain has an SSL/TLS certificate.

---

## Investigation Methodology

The investigation followed these stages:

1. Domain identification.
2. WHOIS registration research.
3. DNS record investigation.
4. Subdomain identification.
5. HTTP response inspection.
6. VirusTotal reputation review.
7. Certificate Transparency investigation.
8. Evidence documentation and analysis.

## Repository Structure

The project is organized as follows:

```text
website-scam-investigation/
│
├── README.md
│
├── Report/
│   └── Website-Scam-Investigation-Report.md
│
├── Evidence/
│   ├── Newbalala/
│   │   └── newbalala-findings.txt
│   │
│   └── Asiacdnstatic/
│       └── asiacdnstatic-findings.txt
│
└── LinkedIn/
    └── project-post.md
```

The directory structure represents the intended organization of the repository. Add each file when it is ready.

## Key Findings

- Three domains were examined.
- Five related subdomains were identified under `newbalala.com`.
- DNS and registration information was collected.
- HTTP 200, 403 and 404 responses were observed.
- VirusTotal returned both zero-detection and one-detection results.
- DNS resolution failed for `asiacdnstatic.com` during the reported HTTPS test.
- Certificate Transparency requests returned an empty JSON result and a later 404 response.

## Skills Demonstrated

- Open-Source Intelligence (OSINT)
- Domain investigation
- DNS analysis
- Subdomain enumeration
- HTTP header analysis
- Threat intelligence research
- VirusTotal analysis
- Technical evidence documentation
- Cybersecurity reporting

## Investigation Limitations

- No screenshots were captured during the investigation.
- Findings are based on the terminal outputs and results shared.
- VirusTotal results may change over time.
- DNS and HTTP responses may change.
- A single security vendor detection does not prove malicious activity.
- No unauthorized access, exploitation or penetration testing was performed.

## Conclusion

This project provided practical experience in investigating suspicious online domains using publicly available cybersecurity tools.

It demonstrates how an analyst can collect technical information, examine domain infrastructure, interpret security indicators and document findings in a structured report.

The investigation did not independently prove that every domain was malicious. Further monitoring and validation would be required.

## Disclaimer

This project is for educational and defensive cybersecurity purposes. Findings represent observations collected during the investigation and should not be treated as a definitive legal finding or proof that a particular person or domain committed fraud.

---

**Author:** Kelechi Happiness Uzoma  
**GitHub:** [kellysxx](https://github.com/kellysxx)
