# Technical Evidence Documentation
## Website Scam Investigation & Threat Analysis

**Investigator:** Kelechi Happiness Uzoma  
**Investigation Period:** 1–2 December 2026  
**Environment:** Kali Linux  
**Investigation Type:** Defensive OSINT and Website Investigation

---

## 1. Purpose of This Document

This document records the technical observations collected during an investigation of three domains associated with a reported suspicious online earning platform:

- `eghduej.com`
- `newbalala.com`
- `asiacdnstatic.com

The purpose was to examine publicly available domain information, DNS records, subdomains, HTTP responses, domain reputation and Certificate Transparency information.

These observations are intended for cybersecurity learning and defensive analysis. They do not independently prove that any domain or individual committed fraud.

## 2. Tools Used

| Tool | Purpose |
|---|---|
| Kali Linux | Investigation environment |
| WHOIS | Domain registration research |
| dig | DNS record investigation |
| cURL | HTTP response and header inspection |
| VirusTotal | Domain reputation checks |
| crt.sh | Certificate Transparency research |

## 3. Evidence: eghduej.com

### 3.1 VirusTotal Investigation

Reported results:

- `eghduej.com`: 0/93 detections.
- `play.eghduej.com`: 0/93 detections.

**Observation:** The reviewed security vendors did not flag these domains in the reported scans.

**Interpretation:** Zero detections do not guarantee that a domain is safe. Reputation results can change as security vendors receive new information.

### 3.2 DNS Investigation

The reported DNS lookup for `play.eghduej.com` returned:

- `104.21.1.221`
- `172.67.128.26`

**Observation:** Two IPv4 addresses were returned.

**Interpretation:** These addresses identify infrastructure used to respond to the DNS query. They should not automatically be treated as the physical location or identity of the website operator.

### 3.3 WHOIS Investigation

A WHOIS lookup for `play.eghduej.com` returned no matching registration information.

**Interpretation:** WHOIS registration information normally applies to registered domain names rather than individual subdomains. This result does not establish malicious activity.

### 3.4 HTTP Investigation

The reported command was:

```bash
curl -I https://eghduej.com
```

Observed response:

- HTTP status: 404
- Protocol: HTTP/2
- Content type: `text/html;charset=UTF-8`
- An `x-amz-cf-id` response header was observed.

**Interpretation:** The requested resource was not found at the time of testing. An HTTP 404 response alone does not prove that a website is malicious.

## 4. Evidence: newbalala.com

### 4.1 Domain Registration

Reported WHOIS information:

- Registrar: NameSilo, LLC
- Creation date: 13 May 2026
- Expiry date: 13 May 2027
- Nameserver: `BRAELYN.NS.CLOUDFLARE.COM`
- Nameserver: `MILAN.NS.CLOUDFLARE.COM`

### 4.2 DNS Investigation

Reported IPv4 addresses:

- `104.21.50.82`
- `172.67.159.124`

**Observation:** DNS returned two IPv4 addresses for the domain.

### 4.3 Subdomain Investigation

The following related subdomains were identified:

1. `play.newbalala.com`
2. `plays.newbalala.com`
3. `api.newbalala.com`
4. `ascdn.newbalala.com`
5. `bzapi.newbalala.com`

These names suggest different possible website functions, but their actual roles were not independently confirmed.

### 4.4 VirusTotal Investigation

Reported results:

| Domain | Detection result |
|---|---:|
| newbalala.com | 1/92 |
| play.newbalala.com | 1/92 |
| plays.newbalala.com | 1/92 |
| api.newbalala.com | 1/92 |
| ascdn.newbalala.com | 0/92 |
| bzapi.newbalala.com | 0/92 |

**Observation:** One security vendor reportedly flagged several of the reviewed domains.

**Interpretation:** A single detection is a reason for further investigation, not conclusive proof of malicious activity.

### 4.5 HTTP Investigation

Reported responses:

| Subdomain | HTTP status | Observation |
|---|---:|---|
| play.newbalala.com | 200 | Login page displayed |
| plays.newbalala.com | 403 | Alibaba OSS AccessDenied |
| ascdn.newbalala.com | 403 | Alibaba OSS AccessDenied |
| api.newbalala.com | 404 | Resource not found |
| bzapi.newbalala.com | 404 | Resource not found |

**Interpretation:**

- HTTP 200 indicates that the requested resource was served successfully.
- HTTP 403 indicates that access to the requested resource was refused.
- HTTP 404 indicates that the requested resource was not found.

These responses describe server behaviour at the time of testing. They do not independently establish malicious intent.

## 5. Evidence: asiacdnstatic.com

### 5.1 DNS Investigation

DNS checks were performed using the `dig` command.

Example:

```bash
dig asiacdnstatic.com
```

Reported nameservers:

- `angelina.ns.cloudflare.com`
- `cash.ns.cloudflare.com`

SOA information was also returned.

The reported queries did not return A, AAAA, CNAME or TXT records.

### 5.2 IPv6 Investigation

Command:

```bash
dig asiacdnstatic.com AAAA
```

Observed result:

- DNS response: `NOERROR`
- No AAAA records returned.

**Interpretation:** The query completed, but no IPv6 address record was returned. This does not establish that the domain is malicious.

### 5.3 HTTPS Investigation

Command:

```bash
curl -I https://asiacdnstatic.com
```

Observed result:

```text
curl: (6) Could not resolve host: asiacdnstatic.com
```

A subsequent verbose HTTPS request also failed because the hostname could not be resolved.

**Interpretation:** An HTTPS connection and TLS handshake could not be established during the test because DNS resolution failed. No certificate details were obtained from this test.

### 5.4 Certificate Transparency Investigation

Command:

```bash
curl -L -s 'https://crt.sh/?q=asiacdnstatic.com&output=json' | head -c 300
```

First reported result:

```text
[]
```

A later request returned an HTML 404 error.

**Interpretation:** The first request returned an empty JSON array. The later request returned a different response. These results do not prove that the domain has never had an SSL/TLS certificate.

## 6. Consolidated Findings

| Investigation area | Main observation |
|---|---|
| Domain research | Three domains examined |
| DNS analysis | IPv4 addresses and nameserver information collected |
| Subdomain research | Five related subdomains identified under newbalala.com |
| HTTP analysis | Responses included 200, 403 and 404 |
| VirusTotal | Zero and one-vendor detection results reported |
| IPv6 | No AAAA record returned for asiacdnstatic.com |
| HTTPS | DNS resolution failure prevented connection |
| Certificate Transparency | Empty JSON result followed by an HTML 404 response |

## 7. Investigation Limitations

The following limitations apply:

- No screenshots were captured during the investigation.
- Findings are based on terminal outputs and results shared during the investigation.
- VirusTotal results may change over time.
- DNS records and HTTP responses may change.
- The identity of the website operators was not independently established.
- No access to internal systems, databases or source code was obtained.
- No unauthorized access, exploitation or penetration testing was performed.
- The technical findings do not independently prove financial fraud.

## 8. Security Recommendations

For anyone encountering a similar online earning platform:

1. Avoid sending additional money to unlock supposed earnings without independent verification.
2. Do not share banking passwords, PINs or verification codes.
3. Preserve transaction receipts, messages and website addresses.
4. Contact the relevant financial institution if a suspicious payment has been made.
5. Report suspected fraud to the appropriate authorities.

For further technical investigation:

1. Continue monitoring the domains.
2. Recheck DNS and HTTP responses at different times.
3. Preserve complete terminal outputs with dates and times.
4. Review future VirusTotal results.
5. Investigate newly discovered subdomains where relevant.

### 9. Conclusion

This evidence document records practical cybersecurity investigation activities involving domain research, DNS analysis, subdomain identification, HTTP response inspection, VirusTotal and Certificate Transparency research.

The work demonstrates how an entry-level cybersecurity analyst can collect technical observations, interpret indicators cautiously and document findings in a structured format.

The investigation identified areas requiring further review, but the available technical observations do not conclusively prove that all investigated domains were malicious.

## 10. Evidence Integrity and Preservation

Evidence integrity is important to ensure that collected information remains accurate and has not been unintentionally modified.

During this investigation, technical findings were documented using command outputs and publicly available security intelligence sources.

### Evidence Preservation

* Record the commands used during investigation.
* Preserve original command outputs where available.
* Record the date and time of evidence collection.
* Avoid modifying original evidence files.
* Use SHA-256 hashing to verify file integrity where applicable.

### Limitations

Screenshots were not captured during this investigation. Findings are therefore documented through written technical observations and available command outputs.

### Integrity Verification

Where original files are available, SHA-256 hashes can be generated to help verify that files have not changed.

Note: A hash can verify file integrity, but it does not independently prove the authenticity or accuracy of the original information.

---

**Author:** Kelechi Happiness Uzoma  
**GitHub:** https://github.com/kellysxx  
**Project:** Website Scam Investigation & Threat Analysis

**Disclaimer:** This document is for educational and defensive cybersecurity purposes. It is not a definitive legal finding or proof that a particular domain or individual committed fraud.
