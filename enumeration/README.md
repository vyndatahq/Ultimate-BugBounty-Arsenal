# Enumeration

> Deep application analysis and endpoint discovery for thorough attack surface mapping.

## Overview

After reconnaissance, enumeration focuses on actively probing discovered assets to identify endpoints, parameters, hidden resources, APIs, and application functionality that could contain vulnerabilities.

## Table of Contents

- [Web Content Discovery](#web-content-discovery)
- [API Enumeration](#api-enumeration)
- [JavaScript Analysis](#javascript-analysis)
- [Parameter Discovery](#parameter-discovery)
- [Directory Brute-forcing](#directory-brute-forcing)
- [Virtual Host Discovery](#virtual-host-discovery)
- [Crawling & Spidering](#crawling--spidering)

---

## Web Content Discovery

### Directory and File Enumeration

**Using ffuf**
```bash
ffuf -u https://target.com/FUZZ -w wordlist.txt -mc 200,301,302,403 -o ffuf_results.json
ffuf -u https://target.com/FUZZ -w wordlist.txt -e .php,.html,.js,.txt,.xml,.json -mc 200,301,302,403
ffuf -u https://target.com/FUZZ -w wordlist.txt -recursion -recursion-depth 2
```

**Using Feroxbuster**
```bash
feroxbuster -u https://target.com -w wordlist.txt -x php,html,js,txt -t 50 -o ferox_output.txt
feroxbuster -u https://target.com -w wordlist.txt --depth 3 -t 100
```

**Using Gobuster**
```bash
gobuster dir -u https://target.com -w wordlist.txt -x php,html,txt -o gobuster_results.txt
gobuster dns -d target.com -w subdomains.txt -o gobuster_dns.txt
gobuster vhost -u https://target.com -w vhosts.txt
```

**Using Dirsearch**
```bash
dirsearch -u https://target.com -e php,html,js,txt -o dirsearch_output.txt
dirsearch -l urls.txt -e * -x 403,404
```

---

## API Enumeration

### API Endpoint Discovery

**Common API Paths**
```
/api, /api/v1, /api/v2, /rest, /graphql
/swagger, /swagger-ui.html, /swagger.json
/api-docs, /openapi.json, /redoc, /docs
```

**Finding API versions**
```bash
ffuf -u https://target.com/api/FUZZ -w <(seq 1 10 | sed 's/^/v/') -mc 200,301,401,403
```

**GraphQL endpoint testing**
```bash
curl -X POST https://target.com/graphql \
  -H "Content-Type: application/json" \
  -d '{"query": "{__schema{types{name,fields{name}}}}"}'
```

---

## JavaScript Analysis

### Extracting Endpoints from JS Files

**Using LinkFinder**
```bash
python3 linkfinder.py -i https://target.com/app.js -o cli
cat js_files.txt | while read url; do python3 linkfinder.py -i $url -o cli; done
```

**Using Katana**
```bash
katana -u https://target.com -jc -d 3 -o katana_endpoints.txt
katana -u https://target.com -ef js -o js_files.txt
```

**Manual JS analysis**
```bash
curl -s https://target.com | grep -oP 'src="[^"]+\.js' | cut -d'"' -f2
curl -s https://target.com/app.js | grep -E "(api_key|apikey|secret|password|token)"
```

**Using SecretFinder**
```bash
python3 SecretFinder.py -i https://target.com/main.js -o secrets.txt
```

---

## Parameter Discovery

### Finding GET/POST Parameters

**Using Arjun**
```bash
arjun -u https://target.com/endpoint -o arjun_params.txt
arjun -u https://target.com/api/user -w params.txt -m GET,POST
```

**Using ParamSpider**
```bash
python3 paramspider.py --domain target.com --output params.txt
```

**Using x8**
```bash
x8 -u "https://target.com/api/user" -w params.txt -o x8_results.txt
```

---

## Directory Brute-forcing

### Effective Brute-forcing Strategies

**Recursive scanning**
```bash
feroxbuster -u https://target.com -w wordlist.txt --depth 4 -t 100 --auto-tune
ffuf -u https://target.com/FUZZ -w wordlist.txt -recursion -recursion-depth 3 -e .php,.html
```

**Extension-based enumeration**
```bash
ffuf -u https://target.com/FUZZ -w files.txt -e .php,.asp,.aspx,.jsp,.html,.js,.txt,.xml,.json,.bak,.old,.zip
ffuf -u https://target.com/FUZZ -w dirs.txt -e .bak,.old,.backup,.swp,.tar.gz,.zip
```

---

## Virtual Host Discovery

**Using Gobuster**
```bash
gobuster vhost -u https://target.com -w vhosts.txt --append-domain
```

**Using ffuf**
```bash
ffuf -u https://target.com -H "Host: FUZZ.target.com" -w wordlist.txt -mc 200,301,302 -fs 1234
```

---

## Crawling & Spidering

### Modern Web Crawlers

**Using Katana**
```bash
katana -u https://target.com -d 3 -o crawl_results.txt
katana -u https://target.com -jc -d 3 -o js_crawl.txt
katana -u https://target.com -ef js,json,xml -o extracted_files.txt
```

**Using Hakrawler**
```bash
echo "https://target.com" | hakrawler -d 3 -plain > hakrawler_urls.txt
cat urls.txt | hakrawler -d 2 | tee crawled_endpoints.txt
```

**Using GoSpider**
```bash
gospider -s "https://target.com" -d 3 -c 10 -t 20 -o gospider_output/
gospider -s "https://target.com" --other-source --include-subs -o gospider_results/
```

---

## Key Takeaways

- Layer your approach with multiple tools for maximum coverage
- Don't ignore 403s - forbidden paths might be bypassable
- JavaScript files reveal endpoints, APIs, and secrets
- Test multiple HTTP methods: GET, POST, PUT, DELETE, PATCH, OPTIONS
- Monitor for rate limiting and adjust thread counts
- Document everything for organized testing

---

**Next Steps**: Proceed to [Vulnerabilities](../vulnerabilities/) for security testing methodologies.
