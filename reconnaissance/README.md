# Reconnaissance

> Information gathering and asset discovery techniques for comprehensive target mapping.

## Overview

Reconnaissance is the foundational phase of bug bounty hunting. The goal is to discover as many assets, subdomains, endpoints, and attack surfaces as possible without directly interacting with the target in potentially harmful ways.

## Table of Contents

- [Subdomain Enumeration](#subdomain-enumeration)
- [DNS Reconnaissance](#dns-reconnaissance)
- [Certificate Transparency](#certificate-transparency)
- [Port Scanning](#port-scanning)
- [Technology Fingerprinting](#technology-fingerprinting)
- [Screenshot & Visual Recon](#screenshot--visual-recon)
- [Google Dorking](#google-dorking)
- [GitHub & Code Repositories](#github--code-repositories)

---

## Subdomain Enumeration

### Passive Subdomain Discovery

**Using Subfinder** (aggregates multiple sources)
```bash
subfinder -d target.com -o subdomains.txt
subfinder -d target.com -all -recursive -o subdomains_recursive.txt
```

**Using Amass** (comprehensive enumeration)
```bash
amass enum -d target.com -o amass_subs.txt
amass enum -passive -d target.com -o passive_subs.txt
```

**Using Assetfinder**
```bash
assetfinder --subs-only target.com > assetfinder_subs.txt
```

**Using Findomain**
```bash
findomain -t target.com -o
```

**Certificate Transparency Logs**
```bash
curl -s "https://crt.sh/?q=%25.target.com&output=json" | jq -r '.[].name_value' | sort -u
```

### Active Subdomain Discovery

**DNS Bruteforcing with PureDNS**
```bash
puredns bruteforce wordlist.txt target.com -r resolvers.txt -w bruteforce_subs.txt
```

**Using ffuf for DNS fuzzing**
```bash
ffuf -w subdomains.txt -u http://FUZZ.target.com -mc 200,301,302,403
```

**Using dnsgen for permutations**
```bash
cat subdomains.txt | dnsgen - | massdns -r resolvers.txt -o S -w permuted_subs.txt
```

### Subdomain Validation

**Check for live subdomains with httpx**
```bash
cat subdomains.txt | httpx -follow-redirects -status-code -title -tech-detect -o live_hosts.txt
```

**Alternative with httprobe**
```bash
cat subdomains.txt | httprobe -c 50 > live_urls.txt
```

---

## DNS Reconnaissance

### DNS Record Enumeration

**Basic DNS queries**
```bash
# A records
dig target.com A +short

# MX records
dig target.com MX +short

# NS records
dig target.com NS +short

# TXT records
dig target.com TXT +short

# ANY records
dig target.com ANY
```

**DNSRecon for comprehensive DNS analysis**
```bash
dnsrecon -d target.com -t std
dnsrecon -d target.com -t axfr  # Zone transfer attempt
```

**Using dnsx for bulk DNS queries**
```bash
cat subdomains.txt | dnsx -a -aaaa -cname -mx -ns -txt -resp -o dns_records.txt
```

### DNS Zone Transfer Testing

```bash
dig axfr @ns1.target.com target.com
host -t axfr target.com ns1.target.com
```

### Reverse DNS Lookups

```bash
# For IP ranges
for ip in $(seq 1 254); do host 192.168.1.$ip; done | grep "domain name pointer"

# Using hakrevdns
cat ip_ranges.txt | hakrevdns -d
```

---

## Certificate Transparency

### CT Log Mining

**crt.sh queries**
```bash
# Basic query
curl -s "https://crt.sh/?q=target.com&output=json" | jq -r '.[].common_name' | sort -u

# Wildcard search
curl -s "https://crt.sh/?q=%25.target.com&output=json" | jq -r '.[].name_value' | sort -u
```

**Using ctfr**
```bash
python3 ctfr.py -d target.com -o ctfr_output.txt
```

**Using certspotter**
```bash
curl -s "https://api.certspotter.com/v1/issuances?domain=target.com&include_subdomains=true&expand=dns_names" | jq -r '.[].dns_names[]' | sort -u
```

---

## Port Scanning

### Fast Port Scanning

**Using Nmap**
```bash
# Fast scan top ports
nmap -T4 -p- --min-rate 1000 target.com -oA nmap_full

# Service version detection
nmap -sV -sC -p 80,443,8080,8443 target.com -oA nmap_services

# All ports scan
nmap -p- -T4 --open target.com -oN nmap_all_ports.txt
```

**Using Masscan** (extremely fast)
```bash
masscan -p1-65535 --rate=1000 192.168.1.0/24 -oL masscan_output.txt
```

**Using Naabu**
```bash
# Single target
naabu -host target.com -top-ports 1000 -o ports.txt

# Multiple targets
cat subdomains.txt | naabu -p - -o all_ports.txt
```

### Port Discovery Workflow

```bash
# 1. Fast port discovery
cat live_hosts.txt | naabu -top-ports 1000 -o discovered_ports.txt

# 2. Service detection on discovered ports
nmap -sV -iL discovered_ports.txt -oA service_detection
```

---

## Technology Fingerprinting

### Web Technology Detection

**Using WhatWeb**
```bash
whatweb target.com -a 3 -v
cat urls.txt | whatweb -i - --log-brief=whatweb_results.txt
```

**Using Wappalyzer CLI**
```bash
wappalyzer https://target.com
```

**Using httpx tech detection**
```bash
cat urls.txt | httpx -tech-detect -o tech_stack.txt
```

**Using Webanalyze**
```bash
webanalyze -host https://target.com -output json
```

### CMS Detection

```bash
# WordPress
wpscan --url https://target.com --enumerate

# Joomla
joomscan -u https://target.com

# Drupal
droopescan scan drupal -u https://target.com
```

### WAF Detection

```bash
# Using wafw00f
wafw00f https://target.com

# Using Nmap
nmap --script http-waf-detect target.com
```

---

## Screenshot & Visual Recon

### Automated Screenshots

**Using Gowitness**
```bash
gowitness file -f urls.txt -P screenshots/
gowitness scan --cidr 192.168.1.0/24
```

**Using Aquatone**
```bash
cat urls.txt | aquatone -out aquatone_screenshots/
```

**Using EyeWitness**
```bash
eyewitness -f urls.txt --web -d eyewitness_output/
```

---

## Google Dorking

### Common Google Dork Patterns

**Finding subdomains**
```
site:*.target.com
site:target.com -www
```

**Finding login pages**
```
site:target.com inurl:login
site:target.com inurl:admin
site:target.com intitle:"login" OR intitle:"signin"
```

**Finding exposed files**
```
site:target.com ext:pdf
site:target.com ext:xlsx OR ext:docx
site:target.com filetype:sql
site:target.com filetype:log
```

**Finding parameters**
```
site:target.com inurl:? OR inurl:&
site:target.com inurl:id= OR inurl:user=
```

**Finding exposed directories**
```
site:target.com intitle:"index of"
site:target.com intitle:"directory listing"
```

**Finding API endpoints**
```
site:target.com inurl:api
site:target.com inurl:v1 OR inurl:v2
```

**Finding exposed credentials**
```
site:target.com "api_key" OR "apikey"
site:target.com "password" filetype:txt
site:target.com inurl:config.php
```

---

## GitHub & Code Repositories

### GitHub Reconnaissance

**Using GitDorker**
```bash
python3 GitDorker.py -tf tokens.txt -q target.com -d dorks/
```

**Manual GitHub searches**
```
org:targetorg password
org:targetorg api_key
org:targetorg secret
"target.com" password
"target.com" filename:config
```

**Using TruffleHog** (find secrets in commits)
```bash
trufflehog git https://github.com/target/repo --json
```

**Using GitLeaks**
```bash
gitleaks detect --source /path/to/repo -v
```

### GitLab, Bitbucket, etc.

Search for organization repositories and exposed secrets:
```
site:gitlab.com "target.com"
site:bitbucket.org "target.com"
```

---

## Reconnaissance Workflow Example

```bash
#!/bin/bash
TARGET="target.com"

# 1. Subdomain enumeration
subfinder -d $TARGET -all -o subs_subfinder.txt
amass enum -passive -d $TARGET -o subs_amass.txt
cat subs_*.txt | sort -u > all_subdomains.txt

# 2. DNS resolution
cat all_subdomains.txt | dnsx -silent -a -resp-only > resolved_ips.txt

# 3. Check for live hosts
cat all_subdomains.txt | httpx -silent -follow-redirects -title -tech-detect -status-code -o live_hosts.txt

# 4. Port scanning
cat all_subdomains.txt | naabu -silent -top-ports 1000 -o ports.txt

# 5. Screenshots
cat live_hosts.txt | gowitness file -f - -P screenshots/

# 6. Technology detection
cat live_hosts.txt | httpx -tech-detect -o technologies.txt

echo "Reconnaissance complete for $TARGET"
```

---

## Key Takeaways

- **Depth over speed**: Thorough recon reveals unique attack surfaces
- **Combine multiple tools**: Different tools find different assets
- **Continuous monitoring**: Assets change; re-scan regularly
- **Document everything**: Keep organized records of discovered assets
- **Respect scope**: Only enumerate authorized targets

---

**Next Steps**: Proceed to [Enumeration](../enumeration/) for deeper application analysis.
