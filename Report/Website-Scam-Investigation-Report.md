# WEBSITE SCAM INVESTIGATION & THREAT ANALYSIS

**Project Type:** Cybersecurity Investigation and OSINT  
**Investigation Period:** 1–2 December 2026  
**Environment:** Kali Linux  
**Investigator:** Kelechi Happiness Uzoma  
**Project Focus:** Website investigation, DNS analysis, domain intelligence and threat assessment

## 1. Executive Summary

This project documents a cybersecurity investigation into websites and domains associated with a suspected online scam.

The investigation began after a reported online earning platform requested an initial payment of ₦4,900 and subsequently requested another ₦25,000 before the user could supposedly withdraw earnings.

The investigation examined three domains:

- `eghduej.com`
- `newbalala.com`
- `asiacdnstatic.com`

The objective was to collect technical information, examine domain infrastructure, review available reputation data and identify indicators that could help assess potential risks.

Tools and services used included Kali Linux, WHOIS, DNS lookup commands, cURL, VirusTotal and Certificate Transparency searches.

The findings revealed differences in DNS configurations, HTTP responses, subdomain structures and reputation results. Some domains had limited security detections, while others returned unusual or restricted responses.

**Important:** The findings identify areas of concern but do not independently prove that every investigated domain is malicious.

## 2. Investigation Objectives

The main objectives were to:

1. Investigate domains associated with a suspected online scam.
2. Collect domain registration information where available.
3. Identify DNS records and associated infrastructure.
4. Discover and investigate related subdomains.
5. Examine HTTP response headers and server responses.
6. Review domain reputation using VirusTotal.
7. Investigate available SSL/TLS and Certificate Transparency information.
8. Document technical evidence and investigation limitations.
9. Produce a professional cybersecurity investigation report.

## 3. Tools and Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Investigation environment |
| WHOIS | Domain registration information |
| dig | DNS record investigation |
| cURL | HTTP response and header analysis |
| VirusTotal | Domain reputation and detection review |
| crt.sh | Certificate Transparency investigation |
| Terminal | Command execution and evidence collection |

## 4. Investigation Methodology

The investigation followed these stages:

**Stage 1 – Domain identification**

The domains identified during the investigation were recorded for technical examination.

**Stage 2 – Domain intelligence**

WHOIS information and available registration details were reviewed.

**Stage 3 – DNS investigation**

DNS records were examined to identify IP addresses, nameservers, and other available records.

**Stage 4 – Subdomain investigation**

Related subdomains were identified and examined for additional information.

**Stage 5 – HTTP investigation**

cURL was used to inspect HTTP response codes and available response headers.

**Stage 6 – Reputation analysis**

VirusTotal results were reviewed to identify security vendor detections.

**Stage 7 – Certificate investigation**

Certificate Transparency information and HTTPS connectivity were examined where possible.

**Stage 8 – Evidence documentation**

The collected findings were organized into text files for reporting and future review.

## 5. Technical Findings

### 5.1 Investigation of eghduej.com

**VirusTotal findings**

- Main domain: 0/93 detections reported.
- `play.eghduej.com`: 0/93 detections reported on 2 December 2026.

These results indicate that the reviewed VirusTotal engines did not flag the domains at the time of the reported scans.

A zero-detection result does not establish that a website is safe.

**WHOIS investigation**

A WHOIS lookup for `play.eghduej.com` returned no matching registration information.

This does not establish that the domain is malicious. WHOIS information normally relates to registered domains rather than individual subdomains.

**DNS investigation**

The DNS lookup for `play.eghduej.com` returned:

- `104.21.1.221`
- `172.67.128.26`

The response status was NOERROR.

**HTTP investigation**

The command:

`curl -I https://eghduej.com`

returned:

- HTTP status: 404
- Protocol: HTTP/2
- Content type: `text/html;charset=UTF-8`

The response also included an `x-amz-cf-id` header and NEL reporting information.

The 404 response indicates that the requested resource was not found at the time of testing. It does not, by itself, prove malicious activity.

**Assessment**

The domain was investigated because of its association with the reported online earning platform. The available results provide useful technical information, but additional evidence would be needed to establish malicious activity.

### 5.2 Investigation of newbalala.com

**WHOIS findings**

The domain registration information collected included:

- Registrar: NameSilo, LLC
- Creation date: 13 May 2026
- Expiry date: 13 May 2027
- Nameserver: `BRAELYN.NS.CLOUDFLARE.COM`
- Nameserver: `MILAN.NS.CLOUDFLARE.COM`

**DNS findings**

The DNS investigation returned:

- `104.21.50.82`
- `172.67.159.124`

**Subdomain investigation**

The following subdomains were identified:

- `play.newbalala.com`
- `plays.newbalala.com`
- `api.newbalala.com`
- `ascdn.newbalala.com`
- `bzapi.newbalala.com`

**VirusTotal findings**

| Domain | Detection result |
|---|---:|
| newbalala.com | 1/92 |
| play.newbalala.com | 1/92 |
| plays.newbalala.com | 1/92 |
| api.newbalala.com | 1/92 |
| ascdn.newbalala.com | 0/92 |
| bzapi.newbalala.com | 0/92 |

The results show that one security vendor flagged several of the reviewed domains at the time of the scans.

A single detection is an indicator requiring further investigation, not conclusive proof of malicious activity.

**HTTP investigation**

| Subdomain | HTTP response | Observation |
|---|---|---|
| play.newbalala.com | 200 | Login page displayed |
| plays.newbalala.com | 403 | Alibaba OSS AccessDenied response |
| ascdn.newbalala.com | 403 | Alibaba OSS AccessDenied response |
| api.newbalala.com | 404 | Requested resource not found |
| bzapi.newbalala.com | 404 | Requested resource not found |

**Analysis**

The investigation identified multiple related subdomains serving different responses.

The login page and API endpoints suggest different website functions, while the 403 responses indicate that access to the requested resources was restricted.

These responses are not proof of compromise or malicious intent. However, documenting the infrastructure and its behaviour is useful when assessing a suspicious online platform.

### 5.3 Investigation of asiacdnstatic.com

**DNS investigation**

The following DNS queries were performed:

- A record
- AAAA record
- NS record
- CNAME record
- TXT record

The domain returned NOERROR for the reported queries, but no A, AAAA, CNAME or TXT records were returned.

The nameservers identified were:

- `angelina.ns.cloudflare.com`
- `cash.ns.cloudflare.com`

The SOA information included:

- Primary nameserver: `angelina.ns.cloudflare.com`
- Responsible authority: `dns.cloudflare.com`
- Serial: `2417283116`
- TTL: 1800 seconds

**HTTPS investigation**

The command:

`curl -I https://asiacdnstatic.com`

returned:

`curl: (6) Could not resolve host: asiacdnstatic.com`

A subsequent verbose HTTPS request also failed because the hostname could not be resolved.

This means that an HTTPS connection and TLS handshake could not be established during the test. Therefore, no certificate details were obtained.

**Certificate Transparency investigation**

The command:

`curl -L -s 'https://crt.sh/?q=asiacdnstatic.com&output=json' | head -c 300`

returned:

`[]`

A later request returned an HTML 404 response from crt.sh.

The results are recorded separately because they were different responses from separate requests.

The crt.sh 404 response does not prove that the domain has no SSL/TLS certificate.

**Assessment**

The domain did not return the requested DNS address records during the investigation. Its HTTPS connection could not be established because DNS resolution failed.

Further investigation would be needed to determine whether the behaviour was temporary, caused by DNS configuration, or related to the domain's operational status.

## 6. Key Findings Across the Investigation

The investigation identified the following:

1. Multiple domains were associated with the reported suspicious online platform.
2. Several related subdomains were identified under `newbalala.com`.
3. VirusTotal reported one detection for several `newbalala.com` domains.
4. The reviewed `eghduej.com` domains had zero detections in the reported scans.
5. Different HTTP response codes were observed, including 200, 403 and 404.
6. The `asiacdnstatic.com` domain did not return the requested DNS address records during testing.
7. HTTPS testing for `asiacdnstatic.com` could not proceed because hostname resolution failed.
8. Certificate Transparency requests returned different responses, including an empty JSON result and a 404 error.

## 7. Security Analysis and Risk Considerations

The investigation identified several areas that deserve additional attention:

- **Domain reputation:** Limited VirusTotal detections should be treated as warning signals rather than final verdicts.
- **Subdomain infrastructure:** Multiple related subdomains may indicate separate application, API and content-delivery functions.
- **HTTP responses:** Login pages, restricted resources and missing endpoints should be documented as part of normal technical investigation.
- **DNS behaviour:** Missing DNS records and failed resolution may indicate configuration or availability issues.
- **Payment requests:** The reported requirement to make additional payments before withdrawing supposed earnings deserves independent verification.

The reported payment behaviour is a concern, but the technical tests alone cannot establish who operated the platform or prove fraud.

## 8. Investigation Limitations

This investigation was limited to publicly available technical information and the commands and results collected during the testing period.

Limitations include:

- No direct access to the suspected platform's internal systems.
- No access to its backend databases or source code.
- No independent verification of the platform operators' identities.
- No complete packet capture or server-side logs.
- No screenshots were captured during the investigation.
- VirusTotal results represent the reported scan snapshots and may change.
- DNS and HTTP responses may change over time.
- The failed HTTPS test for `asiacdnstatic.com` did not establish whether a certificate exists.

The terminal outputs and written findings are therefore the primary evidence available for this report.

## 9. Recommendations

For users who encounter similar online platforms:

1. Avoid sending additional money to unlock supposed earnings without independent verification.
2. Do not share passwords, banking credentials or verification codes.
3. Preserve payment receipts, transaction references, messages and website addresses.
4. Report suspected financial fraud to the relevant financial institution and law enforcement authorities.
5. Avoid downloading unknown applications or files from suspicious platforms.

For further cybersecurity investigation:

1. Continue monitoring the identified domains.
2. Review newly discovered subdomains.
3. Compare future VirusTotal results.
4. Collect DNS and HTTP results at different times.
5. Preserve complete terminal outputs with timestamps.
6. Investigate any additional domains discovered through verified relationships.

## 10. Conclusion

This project provided practical experience in investigating suspicious online domains using open-source intelligence and basic network investigation tools.

The work involved domain information gathering, DNS analysis, subdomain discovery, HTTP response inspection, VirusTotal reputation checks and Certificate Transparency investigation.

The findings highlighted several technical behaviours that required documentation and further assessment.

Although the investigation did not conclusively establish that every domain was malicious, it demonstrated how cybersecurity analysts can collect, interpret and document technical indicators when investigating a suspected online scam.

The project strengthened practical skills in:

- Open-Source Intelligence (OSINT)
- Domain and DNS investigation
- HTTP header analysis
- Subdomain enumeration
- Threat intelligence
- Security research
- Evidence documentation
- Technical reporting

**Project Status:** Investigation completed; findings documented. Further validation and monitoring may be required.

---

**Disclaimer:** This report is for educational and defensive cybersecurity purposes. It documents observations collected during the investigation and does not constitute a definitive legal finding or proof that a particular domain or individual committed fraud.
