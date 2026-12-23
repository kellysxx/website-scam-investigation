# WEBSITE SCAM INVESTIGATION

## Technical Evidence Documentation

**Project:** Website Scam Investigation & Threat Analysis
**Investigation Date:** 1–2 December 2026
**Environment:** Kali Linux
**Investigator:** Kelechi Happiness Uzoma

Extended description:

This document records the technical evidence collected during the investigation of three domains associated with a reported suspicious online platform.
---

## 1. Evidence Collection Summary

Three domains were examined during this investigation:

1. `eghduej.com`
2. `newbalala.com`
3. `asiacdnstatic.com`

The investigation used DNS queries, WHOIS lookups, HTTP requests, VirusTotal and Certificate Transparency searches.

**Evidence limitation:** No screenshots were captured during the investigation. This document records the terminal outputs and results shared during the investigation. It does not claim to contain screenshots or uncollected evidence.

## 2. Evidence A — eghduej.com

### A1. VirusTotal reputation

| Domain           | Reported result |
| ---------------- | --------------: |
| eghduej.com      |            0/93 |
| play.eghduej.com |            0/93 |

Interpretation: No detections were reported in the supplied scan results. This does not guarantee the domains are safe.

### A2. WHOIS lookup

**Target:** `play.eghduej.com`

**Observed result:** No matching WHOIS registration information was returned.

Interpretation: A subdomain does not normally have its own separate domain registration record.

### A3. DNS lookup

**Target:** `play.eghduej.com`

Observed IPv4 addresses:

```text
104.21.1.221
172.67.128.26
```

DNS status: `NOERROR`

Interpretation: DNS successfully returned address records for the hostname.

### A4. HTTP response

Command:

```bash
curl -I https://eghduej.com
```

Observed result:

```text
HTTP/2 404
content-type: text/html;charset=UTF-8
```

Additional observed response information included an `x-amz-cf-id` header and NEL reporting information.

Interpretation: The server returned HTTP 404 for the requested URL. This does not independently establish malicious activity.

---

## 3. Evidence B — newbalala.com

### B1. WHOIS registration information

```text
Domain: newbalala.com
Registrar: NameSilo, LLC
Creation Date: 13 May 2026
Expiry Date: 13 May 2027
```

Nameservers:

```text
BRAELYN.NS.CLOUDFLARE.COM
MILAN.NS.CLOUDFLARE.COM
```

Interpretation: The domain's registration and nameserver information was successfully identified.

### B2. DNS lookup

Observed IPv4 addresses:

```text
104.21.50.82
172.67.159.124
```

Interpretation: DNS resolution returned two IPv4 addresses.

### B3. Subdomain discovery

The following subdomains were identified:

```text
play.newbalala.com
plays.newbalala.com
api.newbalala.com
ascdn.newbalala.com
bzapi.newbalala.com
```

Interpretation: Several related hostnames were identified for further investigation.

### B4. VirusTotal results

| Hostname            | Detection result |
| ------------------- | ---------------: |
| newbalala.com       |             1/92 |
| play.newbalala.com  |             1/92 |
| plays.newbalala.com |             1/92 |
| api.newbalala.com   |             1/92 |
| ascdn.newbalala.com |             0/92 |
| bzapi.newbalala.com |             0/92 |

Interpretation: One security vendor detection was reported for four of the reviewed hostnames. These results require further validation and are not conclusive proof of malware.

### B5. HTTP response results

| Hostname            | Response | Observation              |
| ------------------- | -------: | ------------------------ |
| play.newbalala.com  |      200 | Login page displayed     |
| plays.newbalala.com |      403 | Alibaba OSS AccessDenied |
| ascdn.newbalala.com |      403 | Alibaba OSS AccessDenied |
| api.newbalala.com   |      404 | Resource not found       |
| bzapi.newbalala.com |      404 | Resource not found       |

Interpretation:

- HTTP 200 indicates a successful response.
- HTTP 403 indicates access was denied.
- HTTP 404 indicates the requested resource was not found.

These responses describe server behaviour at the time of testing.

### B6. Local evidence file

The investigation findings were saved in Kali Linux at:

```text
~/Website-Investigation/Evidence/Newbalala/newbalala-findings.txt
```

---

## 4. Evidence C — asiacdnstatic.com

### C1. DNS investigation

Queries performed:

```bash
dig asiacdnstatic.com
dig asiacdnstatic.com A
dig asiacdnstatic.com NS
dig asiacdnstatic.com CNAME
dig asiacdnstatic.com TXT
dig asiacdnstatic.com AAAA
```

Observed findings:

- A query: no IPv4 address records returned.
- AAAA query: no IPv6 address records returned.
- CNAME query: no CNAME record returned.
- TXT query: no TXT record returned.
- NS query: two nameservers returned.

Nameservers:

```text
angelina.ns.cloudflare.com
cash.ns.cloudflare.com
```

SOA information:

```text
Primary nameserver: angelina.ns.cloudflare.com
Responsible authority: dns.cloudflare.com
Serial: 2417283116
TTL: 1800
```

The DNS responses included `NOERROR`.

Interpretation: The domain returned nameserver and SOA information, but the requested address and other record types were not returned during testing.

### C2. HTTPS resolution test

Command:

```bash
curl -I https://asiacdnstatic.com
```

Observed result:

```text
curl: (6) Could not resolve host: asiacdnstatic.com
```

A verbose HTTPS test also failed at hostname resolution.

Interpretation: The connection could not proceed to the HTTPS/TLS handshake. No certificate conclusion can be drawn from this test.

### C3. Certificate Transparency query

Command:

```bash
curl -L -s 'https://crt.sh/?q=asiacdnstatic.com&output=json' | head -c 300
```

First observed result:

```text
[]
```

A later request returned:

```text
404 Not Found
```

The later response was an HTML error page from crt.sh.

Interpretation: The first request returned an empty JSON array. The later request returned an error page. Neither result proves that the domain has never had an SSL/TLS certificate.

### C4. Local evidence file

The findings were saved in Kali Linux at:

```text
~/Website-Investigation/Evidence/Asiacdnstatic/asiacdnstatic-findings.txt
```

---

## 5. Evidence Assessment

| Evidence category        | Result                                                |
| ------------------------ | ----------------------------------------------------- |
| Domain registration      | Registration details identified for newbalala.com     |
| DNS                      | Multiple records and addresses examined               |
| Subdomains               | Five newbalala.com subdomains identified              |
| HTTP                     | 200, 403 and 404 responses observed                   |
| VirusTotal               | Zero and one-vendor detection results recorded        |
| HTTPS                    | DNS resolution failure recorded for asiacdnstatic.com |
| Certificate Transparency | Empty JSON and later 404 response recorded            |

## 6. Evidence Integrity and Limitations

The evidence in this document is based on the results supplied during the investigation.

The following limitations apply:

- Screenshots were not captured.
- Not every complete command output is reproduced here.
- VirusTotal results may change over time.
- DNS records and HTTP responses may change.
- A single VirusTotal detection is not definitive proof of malicious activity.
- A failed DNS lookup does not establish the absence of a TLS certificate.
- No unauthorized access or exploitation was performed.

For future investigations, preserve complete terminal output using `tee`, include timestamps, and capture screenshots of important results.

## 7. Final Evidence Conclusion

The investigation produced useful technical evidence about three domains associated with a reported suspicious online platform.

The collected information included domain registration details, DNS records, subdomains, HTTP responses, VirusTotal results and Certificate Transparency observations.

These findings provide a documented starting point for further threat intelligence research and monitoring.

**Evidence status:** Findings documented from investigation outputs shared during the project. Screenshots were not captured.
