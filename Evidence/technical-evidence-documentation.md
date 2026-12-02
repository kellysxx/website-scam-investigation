# Technical Evidence Documentation

## Project: Website Scam Investigation

**Platform:** Kali Linux  
**Investigation type:** Defensive OSINT and website security investigation  
**Purpose:** To document technical observations about suspicious domains and their online infrastructure.

---

## 1. Investigation Overview

This document records the technical checks performed during the website scam investigation.

The investigation included DNS lookups, HTTP response checks, SSL/TLS observations, IPv6 checks, and public certificate transparency searches.

The domains examined included:

- `newbalala.com`
- `asiacdnstatic.com`

The investigation focused on collecting information and identifying indicators that may require further investigation.

## 2. DNS Investigation

DNS records were checked using the `dig` command in Kali Linux.

Example command:

```bash
dig asiacdnstatic.com
```

The purpose was to examine DNS resolution and identify available records.

### IPv6 Investigation

Command:

```bash
dig asiacdnstatic.com AAAA
```

Observed result:

- DNS response: `NOERROR`
- No AAAA records returned.

**Interpret
