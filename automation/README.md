# Automation

> One-liners, scripts, and workflow automation for efficient bug bounty hunting.

## Overview

Automation is crucial for scaling bug bounty efforts. This section provides battle-tested one-liners, custom scripts, and tool-chaining techniques to maximize efficiency.

## Table of Contents

- [Bash One-Liners](#bash-one-liners)
- [Reconnaissance Automation](#reconnaissance-automation)
- [Enumeration Pipelines](#enumeration-pipelines)
- [Vulnerability Scanning](#vulnerability-scanning)
- [Custom Scripts](#custom-scripts)
- [Tool Chaining](#tool-chaining)
- [Notification Systems](#notification-systems)

---

## Bash One-Liners

### Subdomain Enumeration

```bash
# Combine multiple subdomain tools
subfinder -d target.com -silent | sort -u > subs1.txt && \
amass enum -passive -d target.com -o subs2.txt && \
cat subs1.txt subs2.txt | sort -u | httpx -silent -o live_subs.txt

# Subdomain + HTTP probing in one line
subfinder -d target.com -silent | httpx -silent -follow-redirects -status-code -title -tech-detect

# Subdomain discovery with DNS resolution
subfinder -d target.com -silent | dnsx -silent -a -resp-only | sort -u

# Recursive subdomain enumeration
subfinder -d target.com -all -recursive -silent | anew subdomains.txt
```

### URL Collection

```bash
# Crawl and extract URLs
echo "https://target.com" | katana -jc -d 3 -silent | sort -u > urls.txt

# Extract URLs from multiple domains
cat domains.txt | katana -d 2 -silent | anew all_urls.txt

# Combine crawler outputs
cat domains.txt | hakrawler -d 2 | waybackurls | sort -u > combined_urls.txt

# Get URLs with parameters only
cat urls.txt | grep "?" | qsreplace "FUZZ" > params_urls.txt
```

### JavaScript Analysis

```bash
# Extract JS files and analyze
cat urls.txt | grep "\.js$" | httpx -silent -mc 200 | while read url; do \
  python3 linkfinder.py -i $url -o cli; \
done | sort -u > endpoints.txt

# Find secrets in JS files
cat js_urls.txt | while read url; do \
  curl -s $url | grep -E "(api_key|apikey|token|secret|password)"; \
done

# Extract all JS files from a domain
katana -u https://target.com -ef js -silent | httpx -silent -mc 200 > js_files.txt
```

### Parameter Discovery

```bash
# Extract parameters from URLs
cat urls.txt | unfurl keys | sort -u > parameters.txt

# Test parameters with XSS payloads
cat urls_with_params.txt | qsreplace '"><script>alert(1)</script>' | \
  while read url; do curl -s "$url" | grep -q "alert(1)" && echo "XSS: $url"; done

# Fuzz parameters
cat endpoints.txt | grep "=" | qsreplace "FUZZ" | ffuf -w wordlist.txt -u FUZZ -mc 200
```

### Port Scanning

```bash
# Fast port scan on subdomains
cat subdomains.txt | naabu -silent -top-ports 1000 -o ports.txt

# Port scan + service detection
cat ips.txt | nmap -sV -p- -T4 --open -oA nmap_results

# Combine subdomain discovery with port scanning
subfinder -d target.com -silent | dnsx -silent -a -resp-only | naabu -silent -p - -o ports.txt
```

### Vulnerability Scanning

```bash
# Run Nuclei on discovered URLs
cat urls.txt | nuclei -silent -t nuclei-templates/ -o nuclei_results.txt

# XSS detection pipeline
cat params_urls.txt | qsreplace '"><script>alert(1)</script>' | \
  while read url; do \
    response=$(curl -s "$url"); \
    echo "$response" | grep -q "alert(1)" && echo "Potential XSS: $url"; \
  done

# SQL injection detection
cat urls_with_params.txt | qsreplace "'" | \
  while read url; do \
    curl -s "$url" | grep -iE "(syntax|mysql|sql|warning)" && echo "Potential SQLi: $url"; \
  done

# SSRF testing
cat urls_with_params.txt | qsreplace "http://169.254.169.254/latest/meta-data/" | \
  httpx -silent -mc 200 -match-string "ami-id"
```

### Screenshot Automation

```bash
# Take screenshots of all live hosts
cat urls.txt | gowitness file -f - -P screenshots/

# Screenshot with httpx + gowitness
cat subdomains.txt | httpx -silent | gowitness file -f - -P screenshots/
```

### Content Discovery

```bash
# Directory fuzzing on multiple targets
cat domains.txt | while read domain; do \
  ffuf -u https://$domain/FUZZ -w wordlist.txt -mc 200,301,302,403 -o ${domain}_fuzz.json; \
done

# Recursive content discovery
feroxbuster -u https://target.com -w wordlist.txt --depth 3 -t 100 -o ferox_results.txt
```

---

## Reconnaissance Automation

### Complete Recon Workflow

```bash
#!/bin/bash
TARGET=$1

echo "[+] Starting reconnaissance for $TARGET"

# Subdomain enumeration
echo "[+] Subdomain enumeration..."
subfinder -d $TARGET -all -silent -o subs_subfinder.txt
amass enum -passive -d $TARGET -o subs_amass.txt
cat subs_*.txt | sort -u > all_subdomains.txt

# DNS resolution
echo "[+] Resolving DNS..."
cat all_subdomains.txt | dnsx -silent -a -resp-only > resolved_ips.txt

# HTTP probing
echo "[+] Probing HTTP services..."
cat all_subdomains.txt | httpx -silent -follow-redirects -status-code \
  -title -tech-detect -o live_hosts.txt

# Port scanning
echo "[+] Port scanning..."
cat all_subdomains.txt | naabu -silent -top-ports 1000 -o ports.txt

# URL crawling
echo "[+] Crawling URLs..."
cat live_hosts.txt | katana -jc -d 3 -silent -o crawled_urls.txt

# JavaScript extraction
echo "[+] Extracting JavaScript files..."
cat crawled_urls.txt | grep "\.js$" > js_files.txt

# Screenshots
echo "[+] Taking screenshots..."
cat live_hosts.txt | gowitness file -f - -P screenshots/

echo "[+] Reconnaissance complete for $TARGET"
echo "[+] Results: all_subdomains.txt, live_hosts.txt, ports.txt, crawled_urls.txt"
```

---

## Enumeration Pipelines

### API Endpoint Discovery

```bash
#!/bin/bash
# API discovery pipeline

TARGET=$1

# Find API endpoints
ffuf -u https://$TARGET/FUZZ -w api-wordlist.txt -mc 200,301,401,403 -o api_endpoints.json

# Test for different API versions
for i in {1..5}; do
  curl -s "https://$TARGET/api/v$i" | grep -q "200" && echo "Found: /api/v$i"
done

# GraphQL discovery
for endpoint in /graphql /api/graphql /v1/graphql; do
  curl -s -X POST "https://$TARGET$endpoint" \
    -H "Content-Type: application/json" \
    -d '{"query":"{ __schema { types { name } } }"}' | grep -q "data" && \
    echo "GraphQL found at: $endpoint"
done
```

### JavaScript Secret Hunting

```bash
#!/bin/bash
# Extract secrets from JavaScript files

cat js_files.txt | while read js_url; do
  echo "[+] Analyzing: $js_url"
  
  # Download JS file
  content=$(curl -s "$js_url")
  
  # Search for API keys
  echo "$content" | grep -oE "api[_-]?key['\"]?\s*[:=]\s*['\"]?[a-zA-Z0-9_-]{20,}" && \
    echo "  [!] Potential API key found"
  
  # Search for AWS keys
  echo "$content" | grep -oE "AKIA[0-9A-Z]{16}" && \
    echo "  [!] AWS key found"
  
  # Search for endpoints
  echo "$content" | grep -oE "https?://[a-zA-Z0-9./?=_-]+" | \
    grep -v ".js" | sort -u >> endpoints_from_js.txt
done
```

---

## Vulnerability Scanning

### Automated Nuclei Scanning

```bash
#!/bin/bash
# Continuous Nuclei scanning

TARGET=$1

# Update templates
nuclei -update-templates

# Run scans by severity
nuclei -l urls.txt -t nuclei-templates/vulnerabilities/ -severity critical,high \
  -o critical_high.txt

nuclei -l urls.txt -t nuclei-templates/vulnerabilities/ -severity medium \
  -o medium.txt

nuclei -l urls.txt -t nuclei-templates/cves/ -o cves.txt

# Custom templates
nuclei -l urls.txt -t custom-templates/ -o custom_results.txt

# Send notifications
if [ -s critical_high.txt ]; then
  cat critical_high.txt | notify -silent
fi
```

### XSS Hunting Pipeline

```bash
#!/bin/bash
# Automated XSS hunting

# Collect URLs with parameters
cat urls.txt | grep "=" | qsreplace "FUZZ" > fuzz_urls.txt

# Test with Dalfox
cat fuzz_urls.txt | dalfox pipe --silence --only-poc | tee xss_findings.txt

# Test with XSStrike
cat fuzz_urls.txt | while read url; do
  python3 xsstrike.py -u "$url" --skip-dom --skip-crawling
done

# Manual payload testing
payload='"><script>alert(document.domain)</script>'
cat fuzz_urls.txt | qsreplace "$payload" | httpx -silent -match-regex "alert\(document.domain\)"
```

### SQL Injection Detection

```bash
#!/bin/bash
# SQL injection detection pipeline

# Error-based detection
cat urls_with_params.txt | qsreplace "'" | httpx -silent -match-regex \
  "(SQL|mysql|syntax|sqlite|postgresql|oracle)" -o potential_sqli.txt

# Time-based detection
cat urls_with_params.txt | while read url; do
  time_check=$(curl -w "%{time_total}" -s -o /dev/null "${url}' AND SLEEP(5)--")
  if (( $(echo "$time_check > 5" | bc -l) )); then
    echo "Potential time-based SQLi: $url"
  fi
done

# SQLMap automation
cat potential_sqli.txt | while read url; do
  sqlmap -u "$url" --batch --level 3 --risk 2 --dbs --threads 10
done
```

---

## Custom Scripts

### Multi-Target Scanner

```bash
#!/bin/bash
# Scan multiple targets efficiently

TARGETS_FILE=$1

cat $TARGETS_FILE | while read target; do
  echo "[+] Scanning $target"
  
  # Create output directory
  mkdir -p results/$target
  
  # Subdomain enumeration
  subfinder -d $target -silent | anew results/$target/subdomains.txt
  
  # Live host checking
  cat results/$target/subdomains.txt | httpx -silent -o results/$target/live.txt
  
  # Content discovery
  cat results/$target/live.txt | while read url; do
    ffuf -u $url/FUZZ -w common.txt -mc 200,301,302,403 -o results/$target/content.json
  done
  
  # Vulnerability scanning
  cat results/$target/live.txt | nuclei -silent -o results/$target/nuclei.txt
  
  echo "[+] Completed $target"
done
```

### Continuous Monitoring

```bash
#!/bin/bash
# Monitor targets for changes

TARGET=$1
INTERVAL=3600  # 1 hour

while true; do
  echo "[+] Running scan at $(date)"
  
  # Current scan
  subfinder -d $TARGET -silent | sort > current_subs.txt
  
  # Compare with previous
  if [ -f previous_subs.txt ]; then
    NEW_SUBS=$(comm -13 previous_subs.txt current_subs.txt)
    
    if [ ! -z "$NEW_SUBS" ]; then
      echo "[!] New subdomains found:"
      echo "$NEW_SUBS"
      echo "$NEW_SUBS" | notify -silent
      
      # Scan new subdomains
      echo "$NEW_SUBS" | httpx -silent | nuclei -silent
    fi
  fi
  
  mv current_subs.txt previous_subs.txt
  sleep $INTERVAL
done
```

---

## Tool Chaining

### Complete Bug Bounty Pipeline

```bash
#!/bin/bash
# End-to-end bug bounty automation

TARGET=$1

# Phase 1: Asset Discovery
echo "[Phase 1] Asset Discovery"
subfinder -d $TARGET -all -recursive -silent | \
  dnsx -silent -a -resp-only | \
  httpx -silent -follow-redirects -title -status-code -tech-detect | \
  tee live_hosts.txt

# Phase 2: URL Collection
echo "[Phase 2] URL Collection"
cat live_hosts.txt | katana -jc -d 3 -silent | \
  uro | \
  tee all_urls.txt

# Phase 3: Parameter Discovery
echo "[Phase 3] Parameter Discovery"
cat all_urls.txt | grep "=" | \
  qsreplace "FUZZ" | \
  tee parameterized_urls.txt

# Phase 4: Vulnerability Scanning
echo "[Phase 4] Vulnerability Scanning"
cat all_urls.txt | nuclei -t nuclei-templates/ -silent -o nuclei_results.txt

# Phase 5: Focused Testing
echo "[Phase 5] Focused Testing - XSS"
cat parameterized_urls.txt | dalfox pipe --silence --only-poc > xss_results.txt

echo "[Phase 6] Focused Testing - SQLi"
cat parameterized_urls.txt | qsreplace "'" | \
  httpx -silent -match-regex "SQL|mysql|syntax" > sqli_potential.txt

# Phase 7: Screenshots
echo "[Phase 7] Visual Documentation"
cat live_hosts.txt | gowitness file -f - -P screenshots/

echo "[+] Pipeline complete! Check results files."
```

---

## Notification Systems

### Notify Setup

```bash
# Install notify
go install -v github.com/projectdiscovery/notify/cmd/notify@latest

# Configure provider (example: Discord)
notify -provider discord -discord-webhook-url "WEBHOOK_URL" -msg "Test message"

# Use in pipelines
nuclei -l urls.txt -severity critical,high | notify -silent
```

### Custom Webhook Notifications

```bash
#!/bin/bash
# Send findings to Discord/Slack

send_notification() {
  local message=$1
  local webhook="YOUR_WEBHOOK_URL"
  
  curl -X POST $webhook \
    -H "Content-Type: application/json" \
    -d "{\"content\": \"$message\"}"
}

# Use in scripts
if [ -s critical_findings.txt ]; then
  send_notification "Critical vulnerabilities found in $TARGET!"
fi
```

---

## Tips for Effective Automation

1. **Parallelize wisely** - Use tools like `parallel` or `xargs` for multi-threading
2. **Rate limiting** - Respect target infrastructure with `-t` and `-c` flags
3. **Output management** - Use `tee` and `anew` to avoid data loss
4. **Error handling** - Add checks and logging to scripts
5. **Modular approach** - Build reusable components
6. **Version control** - Track your custom scripts with Git
7. **Continuous updates** - Regularly update tools and wordlists

---

**Next Steps**: Check [Tools](../tools/) for detailed tool installation and usage guides.
