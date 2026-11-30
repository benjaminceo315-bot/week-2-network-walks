# theHarvester OSINT Reconnaissance - Microsoft.com

# NETWORKWALKS B084C - Week 2 PM

## Footprinting & Reconnaissance Report

**Student:** benjamin obi chiemego  
**Program:** Networkwalks Cybersecurity Internship  
**Batch:** B084C  
**Week:** 02  
**Module:** PM1 - Footprinting, Reconnaissance  
**Target Domain:** `Microsoft.com`  
**Operating System:** kali

## Disclaimer

This assessment was conducted for educational and authorized security research purposes only. theHarvester performs passive reconnaissance by gathering publicly available information from search engines and OSINT data sources. No direct interaction with Microsoft systems was performed.

## Reconnaissance Report

- **Target:** `microsoft.com`
- **Tool:** theHarvester (Kali Linux)
- **Assessment type:** Passive footprinting / OSINT
- **Date:** 2026-11-30

## Objective

Identify publicly available email addresses, subdomains, and host information associated with `microsoft.com` using theHarvester.

## Commands Used

### Task 1: Enumeration Using Baidu

```bash
theHarvester -d microsoft.com -l 1000 -b baidu
```

| Parameter | Description |
|---|---|
| `-d` | Target domain |
| `-l` | Maximum number of results |
| `-b` | Data source |

The Baidu source was queried for publicly indexed domain information. Example subdomains that may appear in public OSINT results include:

- `support.microsoft.com`
- `learn.microsoft.com`
- `docs.microsoft.com`
- `azure.microsoft.com`
- `developer.microsoft.com`

Actual results vary based on available search-engine data.

### Task 2: Enumeration Using All Sources

```bash
theHarvester -d microsoft.com -l 50 -b all
```

| Parameter | Description |
|---|---|
| `-d` | Target domain |
| `-l` | Maximum number of results |
| `-b all` | Query every supported source |

Using all available sources provides a broader view of the public footprint. Example subdomains include:

- `learn.microsoft.com`
- `portal.microsoft.com`
- `azure.microsoft.com`
- `support.microsoft.com`
- `security.microsoft.com`
- `developer.microsoft.com`

## Evidence Screenshots

![theHarvester evidence 1](Screenshot%202026-11-30%20094747.png)

![theHarvester evidence 2](Screenshot%202026-11-30%20094902.png)

![theHarvester evidence 3](Screenshot%202026-11-30%20095215.png)

![theHarvester evidence 4](Screenshot%202026-11-30%20095347.png)

## Security Implications

Passive reconnaissance data can help map organizational infrastructure and may reveal:

- Additional subdomains and forgotten assets
- Publicly indexed hosts and DNS-related information
- Public email addresses that increase phishing risk
- Expanded attack-surface information
- Potentially exposed services that require monitoring

Organizations can use the same techniques internally to understand and reduce their publicly exposed information.

## Key Takeaways

- Passive reconnaissance reveals information without directly interacting with the target.
- Different data sources produce different results.
- Publicly exposed email addresses can increase phishing risk.
- Discovered subdomains expand the potential attack surface.
- Regular OSINT assessments help organizations understand their public footprint.

## References

- [Kali Linux](https://www.kali.org/)
- [theHarvester](https://github.com/laramies/theHarvester)
- [OWASP Testing Guide](https://owasp.org/)
