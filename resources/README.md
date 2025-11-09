# Resources

> Learning materials, checklists, report templates, and references for bug bounty hunting.

## Table of Contents

- [Learning Paths](#learning-paths)
- [Bug Bounty Platforms](#bug-bounty-platforms)
- [Testing Checklists](#testing-checklists)
- [Report Templates](#report-templates)
- [Wordlists](#wordlists)
- [Useful Links](#useful-links)
- [Books and Courses](#books-and-courses)

---

## Learning Paths

### Beginner Path

**Month 1-2: Foundations**
- Learn HTTP/HTTPS fundamentals
- Understand web application architecture
- Study OWASP Top 10 vulnerabilities
- Set up testing environment (Burp Suite, browser tools)
- Practice on intentionally vulnerable apps (DVWA, PortSwigger labs)

**Month 3-4: Reconnaissance & Enumeration**
- Learn subdomain enumeration techniques
- Practice with tools: Subfinder, Amass, ffuf
- Understand DNS, port scanning, technology fingerprinting
- Learn to read and analyze JavaScript files
- Practice building reconnaissance workflows

**Month 5-6: Vulnerability Testing**
- Deep dive into specific vulnerabilities (XSS, SQLi, IDOR, SSRF)
- Learn manual testing techniques
- Practice with tools: Nuclei, Dalfox, SQLMap
- Start testing on real bug bounty programs (low-hanging fruit)
- Focus on learning to write clear reports

### Intermediate Path

**Focus Areas**:
- Business logic vulnerabilities
- Authentication and authorization flaws
- API security testing
- Advanced exploitation techniques
- Building custom automation scripts
- Developing testing methodologies

**Recommended Practice**:
- Test on programs with higher payouts
- Participate in live hacking events
- Build a personal automation toolkit
- Study disclosed reports for patterns
- Focus on specific vulnerability types to become expert

### Advanced Path

**Expertise Development**:
- Zero-day research
- Complex vulnerability chains
- Advanced bypass techniques
- Custom tool development
- Platform-specific vulnerabilities (mobile, IoT, blockchain)
- Contributing to security community

---

## Bug Bounty Platforms

### Major Platforms

**HackerOne**
- Website: https://hackerone.com
- Programs: 2000+
- Best for: All skill levels
- Features: Triaging, mediation, live hacking events

**Bugcrowd**
- Website: https://bugcrowd.com
- Programs: 1500+
- Best for: All skill levels
- Features: Crowd rankings, diverse programs

**Intigriti**
- Website: https://intigriti.com
- Programs: 500+
- Best for: European researchers
- Features: Monthly leaderboards, bounty boosts

**YesWeHack**
- Website: https://yeswehack.com
- Programs: 700+
- Best for: European/French researchers
- Features: Bug bounty and VDP programs

**Synack**
- Website: https://synack.com
- Programs: Private/invite-only
- Best for: Experienced researchers
- Features: Vetted researchers, regular payouts

**HackenProof**
- Website: https://hackenproof.com
- Programs: Focus on Web3/blockchain
- Best for: Blockchain security researchers

### Platform Comparison

| Platform | Public Programs | Private Programs | Avg. Payout | Triaging |
|----------|----------------|------------------|-------------|----------|
| HackerOne | High | High | $500-$2000 | Yes |
| Bugcrowd | High | Medium | $400-$1500 | Yes |
| Intigriti | Medium | Low | $300-$1200 | Yes |
| YesWeHack | Medium | Low | $300-$1000 | Yes |
| Synack | None | High | $1000+ | Automated |

---

## Testing Checklists

### General Testing Checklist

**Reconnaissance Phase**
- [ ] Subdomain enumeration (multiple tools)
- [ ] DNS record analysis
- [ ] Port scanning
- [ ] Technology fingerprinting
- [ ] Certificate transparency mining
- [ ] Google dorking
- [ ] GitHub/GitLab reconnaissance
- [ ] Archive.org/Wayback Machine analysis

**Enumeration Phase**
- [ ] Directory brute-forcing
- [ ] Virtual host discovery
- [ ] API endpoint discovery
- [ ] JavaScript file analysis
- [ ] Parameter discovery
- [ ] Crawling and spidering
- [ ] Hidden resource identification
- [ ] Version disclosure checks

**Vulnerability Testing**
- [ ] OWASP Top 10 vulnerabilities
- [ ] Authentication bypass attempts
- [ ] Authorization issues (IDOR, privilege escalation)
- [ ] Business logic flaws
- [ ] File upload vulnerabilities
- [ ] Security misconfigurations
- [ ] Information disclosure
- [ ] Rate limiting issues

**Documentation**
- [ ] Clear proof-of-concept
- [ ] Impact assessment
- [ ] Reproduction steps
- [ ] Remediation recommendations
- [ ] Screenshots/videos where applicable

### API Testing Checklist

- [ ] Discover all API endpoints
- [ ] Test authentication mechanisms
- [ ] Check authorization on each endpoint
- [ ] Test with different HTTP methods (GET, POST, PUT, DELETE, PATCH)
- [ ] Examine rate limiting
- [ ] Test for IDOR vulnerabilities
- [ ] Check for mass assignment
- [ ] Verify input validation
- [ ] Test API versioning issues
- [ ] Check for excessive data exposure
- [ ] Test GraphQL endpoints (if applicable)
- [ ] Verify CORS configuration
- [ ] Check for sensitive data in responses

### Mobile Application Checklist

- [ ] Decompile and analyze APK/IPA
- [ ] Extract hardcoded secrets
- [ ] Analyze API endpoints used
- [ ] Test SSL pinning bypass
- [ ] Check for insecure data storage
- [ ] Test authentication flows
- [ ] Examine deep links
- [ ] Check for code injection vulnerabilities
- [ ] Test inter-app communication
- [ ] Verify permissions usage

---

## Report Templates

### Critical Vulnerability Template

```markdown
**Title**: [Clear, concise description of the vulnerability]

**Severity**: Critical

**Vulnerability Type**: [e.g., Remote Code Execution, SQL Injection]

**Description**:
[Brief explanation of the vulnerability and where it exists]

**Impact**:
[Detailed explanation of what an attacker can achieve]
- Complete server compromise
- Access to all user data
- Ability to execute arbitrary commands

**Steps to Reproduce**:
1. Navigate to https://target.com/vulnerable-endpoint
2. Send the following payload: [payload]
3. Observe the following behavior: [behavior]
4. Confirm execution: [confirmation method]

**Proof of Concept**:
```
[Include actual PoC - code, requests, screenshots]
```

**Remediation**:
- Immediate: [Quick fix]
- Long-term: [Proper solution]

**References**:
- [Related CVE or resources]
```

### Medium/Low Severity Template

```markdown
**Title**: [Vulnerability description]

**Severity**: Medium/Low

**Vulnerability Type**: [e.g., Information Disclosure, Open Redirect]

**Description**:
[What is the vulnerability]

**Impact**:
[Realistic impact assessment]

**Steps to Reproduce**:
1. [Step 1]
2. [Step 2]
3. [Step 3]

**Proof of Concept**:
[Screenshot or curl command]

**Suggested Fix**:
[Remediation advice]
```

---

## Wordlists

### Essential Wordlists

**SecLists** (Most comprehensive)
```bash
git clone https://github.com/danielmiessler/SecLists.git

# Common locations:
# SecLists/Discovery/Web-Content/common.txt
# SecLists/Discovery/Web-Content/raft-large-files.txt
# SecLists/Discovery/Web-Content/api/api-endpoints.txt
# SecLists/Fuzzing/XSS/XSS-Bypass-Filters-Evasion.txt
# SecLists/Fuzzing/SQLi/SQL-Injection-Payload-List.txt
```

**Assetnote Wordlists** (High-quality, curated)
```bash
wget https://wordlists-cdn.assetnote.io/data/manual/best-dns-wordlist.txt
wget https://wordlists-cdn.assetnote.io/data/manual/2m-subdomains.txt
```

**Custom Wordlist Building**
```bash
# Generate custom wordlist from target
cewl https://target.com -m 5 -w custom_wordlist.txt

# Combine multiple wordlists
cat wordlist1.txt wordlist2.txt | sort -u > combined.txt
```

### Recommended Wordlists by Purpose

**Subdomain Enumeration**
- `all.txt` (comprehensive subdomain list)
- `subdomains-top1million-110000.txt` from SecLists
- Assetnote's best-dns-wordlist

**Directory Brute-forcing**
- `directory-list-2.3-medium.txt` from SecLists
- `raft-large-directories.txt` from SecLists
- Custom wordlist from target's JavaScript files

**API Fuzzing**
- `api-endpoints.txt` from SecLists
- Custom-built from GraphQL introspection
- Swagger/OpenAPI definitions

**Parameter Discovery**
- `burp-parameter-names.txt` from SecLists
- Custom params from JavaScript analysis

---

## Useful Links

### Documentation & References

**OWASP**
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- OWASP Testing Guide: https://owasp.org/www-project-web-security-testing-guide/
- OWASP Cheat Sheets: https://cheatsheetseries.owasp.org/

**PortSwigger**
- Web Security Academy: https://portswigger.net/web-security
- Research Blog: https://portswigger.net/research

**HackerOne Resources**
- Hacker101: https://hacker101.com/
- Disclosed Reports: https://hackerone.com/hacktivity

### Communities

**Forums & Discussion**
- Reddit: r/bugbounty, r/netsec
- Twitter: Security researchers and bug bounty hunters
- Discord: Various bug bounty servers

**Blogs to Follow**
- Portswigger Research
- Google Project Zero
- NahamSec Blog
- PentesterLand
- Intigriti Blog

### Tools & Resources

**Online Tools**
- CyberChef: https://gchq.github.io/CyberChef/
- Request Bin: https://requestbin.com/
- Webhook.site: https://webhook.site/
- URL Decoder/Encoder: Multiple available

---

## Books and Courses

### Recommended Books

**Beginner**
- "The Web Application Hacker's Handbook" by Dafydd Stuttard
- "Bug Bounty Bootcamp" by Vickie Li
- "Real-World Bug Hunting" by Peter Yaworski

**Intermediate**
- "The Hacker Playbook 3" by Peter Kim
- "Web Hacking 101" by Peter Yaworski
- "Mastering Modern Web Penetration Testing" by Prakhar Prasad

**Advanced**
- "The Browser Hacker's Handbook" by Wade Alcorn et al.
- "Black Hat Python" by Justin Seitz
- "Gray Hat Hacking" by various authors

### Online Courses

**Free**
- PortSwigger Web Security Academy
- HackerOne Hacker101
- OWASP WebGoat
- PentesterLab (free tier)

**Paid**
- Offensive Security (OSWE, OSCP)
- TCM Security courses
- PentesterAcademy
- Bugcrowd University

---

## Tips for Success

1. **Start small** - Begin with easy targets and build confidence
2. **Be patient** - Bug bounty takes time to become profitable
3. **Specialize** - Become expert in specific vulnerability types
4. **Automate** - Build tools and scripts for efficiency
5. **Network** - Connect with other researchers
6. **Stay updated** - Follow latest vulnerabilities and techniques
7. **Quality over quantity** - Focus on high-impact findings
8. **Read disclosures** - Learn from others' findings
9. **Respect scope** - Always follow program rules
10. **Keep learning** - Security landscape constantly evolves

---

## Final Thoughts

Bug bounty hunting combines technical skills, creativity, persistence, and patience. Success doesn't come overnight, but with consistent effort and continuous learning, you can build a rewarding career in security research.

**Remember**:
- Always hack legally and ethically
- Respect program rules and scope
- Report responsibly
- Help make the internet safer

**Happy Hunting! 🎯**
