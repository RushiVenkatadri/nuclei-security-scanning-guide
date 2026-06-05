# 🚀 Mastering Nuclei: Practical Guide for Security Testing

![Nuclei](https://img.shields.io/badge/Nuclei-Security%20Scanner-blue)
![Cybersecurity](https://img.shields.io/badge/Cybersecurity-Web%20Security-red)
![Bug Bounty](https://img.shields.io/badge/Bug%20Bounty-Hunting-green)

## 📖 Overview

Nuclei is a fast and customizable vulnerability scanner developed by ProjectDiscovery. It uses community-driven templates to identify security misconfigurations, exposed services, missing security headers, known CVEs, exposed panels, and many other vulnerabilities.

Unlike traditional scanners that rely solely on signatures, Nuclei combines speed, flexibility, and automation through YAML-based templates.

This repository explains:

* What Nuclei is
* How it works
* Installation process
* Important commands
* Template usage
* Reconnaissance workflows
* Bug bounty applications
* Security best practices

---

# What is Nuclei?

Nuclei is an open-source vulnerability scanner created by ProjectDiscovery.

It sends requests to targets and compares responses against predefined templates that describe security issues.

### Example

Instead of manually checking:

* Missing Security Headers
* Exposed Git Repositories
* Misconfigured S3 Buckets
* Known CVEs

Nuclei automates the entire process.

---

# How Nuclei Works

```text
Target
   ↓
Templates
   ↓
HTTP/DNS/TCP Requests
   ↓
Response Matching
   ↓
Vulnerability Detection
```

Nuclei performs:

1. Send request
2. Receive response
3. Match response patterns
4. Generate findings

---

# Installation

## Linux

```bash
go install -v github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest
```

## MacOS

```bash
brew install nuclei
```

## Verify Installation

```bash
nuclei -version
```

---

# Updating Templates

Templates are frequently updated.

```bash
nuclei -update-templates
```

Check template version:

```bash
nuclei -tl
```

---

# Template Categories

Nuclei provides templates for:

| Category         | Purpose                    |
| ---------------- | -------------------------- |
| CVEs             | Known vulnerabilities      |
| Exposure         | Information disclosure     |
| Misconfiguration | Security misconfigurations |
| Technologies     | Technology detection       |
| DNS              | DNS issues                 |
| SSL              | TLS misconfigurations      |
| Default Logins   | Weak credentials           |
| Panels           | Admin interfaces           |
| Files            | Sensitive files            |
| Headless         | Browser-based checks       |

---

# Basic Scan

```bash
nuclei -u https://example.com
```

---

# Scan Multiple Targets

```bash
nuclei -l targets.txt
```

Example:

```text
https://site1.com
https://site2.com
https://site3.com
```

---

# Scan Specific Categories

## Exposure Checks

```bash
nuclei -u https://example.com -tags exposure
```

## Misconfiguration Checks

```bash
nuclei -u https://example.com -tags misconfig
```

## CVE Checks

```bash
nuclei -u https://example.com -tags cve
```

---

# Save Results

```bash
nuclei -l targets.txt -o results.txt
```

---

# Severity Filtering

Only Critical findings:

```bash
nuclei -u https://example.com -severity critical
```

Medium and High:

```bash
nuclei -u https://example.com -severity medium,high
```

---

# Technology Detection

```bash
nuclei -u https://example.com -tags tech
```

Useful for:

* Reconnaissance
* Attack surface mapping
* Technology fingerprinting

---

# Common Findings

## Missing Security Headers

Examples:

```text
Content-Security-Policy
X-Frame-Options
Strict-Transport-Security
Permissions-Policy
Referrer-Policy
```

Impact:

* Clickjacking
* Information disclosure
* Reduced browser security

---

## Exposed Panels

Examples:

```text
Jenkins
Grafana
Kibana
WordPress Admin
phpMyAdmin
```

---

## Exposed Files

Examples:

```text
.git
.env
backup.zip
config.php.bak
```

---

# Nuclei in Bug Bounty

A common workflow:

```text
Subfinder
 ↓
Httpx
 ↓
Nuclei
 ↓
Manual Verification
 ↓
Report
```

Example:

```bash
subfinder -d example.com | httpx | nuclei
```

---

# Important Flags

## Silent Mode

```bash
-silent
```

## JSON Output

```bash
-json
```

## Rate Limiting

```bash
-rl 100
```

## Custom Templates

```bash
-t templates/
```

---

# Creating Custom Templates

Example:

```yaml
id: example-template

info:
  name: Example Check
  severity: low

requests:
  - method: GET
    path:
      - "{{BaseURL}}"

    matchers:
      - type: word
        words:
          - "Welcome"
```

---

# Best Practices

✅ Always obtain authorization

✅ Verify findings manually

✅ Keep templates updated

✅ Use rate limiting

✅ Understand impact before reporting

✅ Follow responsible disclosure

---

# Advantages of Nuclei

✔ Extremely Fast

✔ Lightweight

✔ Automation Friendly

✔ Large Community

✔ Thousands of Templates

✔ Easy Integration

✔ Bug Bounty Friendly

---

# Limitations

❌ False Positives Possible

❌ Requires Manual Validation

❌ Template Dependent

❌ Cannot Replace Human Testing

---

# Learning Resources

Official Documentation:

https://docs.projectdiscovery.io

Official Templates:

https://github.com/projectdiscovery/nuclei-templates

Official Website:

https://projectdiscovery.io

---

# Disclaimer

This repository is created for educational and authorized security testing purposes only.

Always obtain proper permission before scanning any target.

Unauthorized scanning may violate laws, terms of service, or organizational policies.

---

⭐ If you found this repository useful, consider giving it a star.
