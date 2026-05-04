# wxakit — WhoisXML API Command-Line Tool

[![PyPI version](https://badge.fury.io/py/wxakit.svg)](https://pypi.org/project/wxakit/)
[![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A command-line tool and Python SDK for the [WhoisXML API](https://www.whoisxmlapi.com) covering WHOIS, DNS, IP intelligence, domain research, security, email verification, and more.

---

## Installation

### Option A — Standalone executable (no Python required)

Download `wxakit.exe` from the [Releases](../../releases) page and place it anywhere on your machine. No installation needed.

### Option B — pip (Python 3.9+)

```bash
pip install wxakit
```

---

## API Key

All commands require a WhoisXML API key. Get a free key (500 credits) at [whoisxmlapi.com](https://www.whoisxmlapi.com).

### Setting your key

**Recommended — set once as an environment variable:**

```bash
# Windows (Command Prompt — persists for current session)
set WXA_API_KEY=your_key_here

# Windows (PowerShell — persists for current session)
$env:WXA_API_KEY = "your_key_here"

# Windows (permanent — PowerShell, survives reboots)
[Environment]::SetEnvironmentVariable("WXA_API_KEY", "your_key_here", "User")

# macOS / Linux
export WXA_API_KEY=your_key_here

# Add to ~/.bashrc or ~/.zshrc to make it permanent
echo 'export WXA_API_KEY=your_key_here' >> ~/.bashrc
```

**Alternative — pass it on every command:**

```bash
wxakit whois apple.com --key your_key_here
```

Once `WXA_API_KEY` is set, you never need to type `--key` again.

---

## Output Options

Every command supports these three output flags:

| Flag | Short | Description |
|---|---|---|
| `--json` | `-j` | Print results as JSON to the terminal |
| `--csv` | `-c` | Print results as CSV to the terminal |
| `--output-file PATH` | `-o` | Write to a file (JSON by default; combine with `--csv` for CSV) |

**Examples:**

```bash
wxakit whois apple.com --json
wxakit subdomains github.com --csv
wxakit subdomains github.com --csv --output-file subs.csv
wxakit dns google.com --type MX --json --output-file mx.json
```

`--json` and `--csv` are mutually exclusive. Using `--output-file` without `--csv` writes JSON.

---

## Commands

### `whois` — WHOIS Lookup

Look up domain registration data: registrant, registrar, dates, name servers, status.

```bash
wxakit whois <domain>
```

**Arguments:**
| Argument | Description |
|---|---|
| `domain` | Domain name or IP address |

**Options:**
| Option | Short | Description |
|---|---|---|
| `--key TEXT` | `-k` | API key (or set `WXA_API_KEY`) |
| `--json` | `-j` | Output as JSON |
| `--csv` | `-c` | Output as CSV |
| `--output-file PATH` | `-o` | Write to file |

**Examples:**
```bash
wxakit whois apple.com
wxakit whois github.com --json
wxakit whois 8.8.8.8
wxakit whois microsoft.com --csv --output-file microsoft-whois.csv
```

**Returns:** Domain name, Created/Updated/Expires dates, Registrar, Status, Registrant name/org/country/email, Name servers

---

### `domain-info` — Enriched Domain Info

Like WHOIS, but recovers fields that are currently redacted using historical records. Useful for privacy-shielded domains.

```bash
wxakit domain-info <domain>
```

**Arguments:**
| Argument | Description |
|---|---|
| `domain` | Domain name to look up |

**Options:**
| Option | Short | Description |
|---|---|---|
| `--show-redacted` | `-R` | Show historically known values that are now privacy-redacted |
| `--key TEXT` | `-k` | API key |
| `--json` | `-j` | Output as JSON |
| `--csv` | `-c` | Output as CSV |
| `--output-file PATH` | `-o` | Write to file |

**Examples:**
```bash
wxakit domain-info apple.com
wxakit domain-info apple.com --show-redacted
wxakit domain-info apple.com --json --output-file apple-info.json
```

**Returns:** Domain name, dates, registrar, WHOIS server, status, name servers, registrant/admin/tech contact details. Fields hidden by the registrar are shown with a `(redacted now)` marker when `--show-redacted` is used.

---

### `dns` — DNS Lookup

Query DNS records for a domain.

```bash
wxakit dns <domain> [--type RECORD_TYPE]
```

**Arguments:**
| Argument | Description |
|---|---|
| `domain` | Domain name to query |

**Options:**
| Option | Short | Default | Description |
|---|---|---|---|
| `--type TEXT` | `-t` | `ANY` | Record type: `A`, `AAAA`, `MX`, `NS`, `TXT`, `CNAME`, `SOA`, `SRV`, `CAA` |
| `--key TEXT` | `-k` | | API key |
| `--json` | `-j` | | Output as JSON |
| `--csv` | `-c` | | Output as CSV |
| `--output-file PATH` | `-o` | | Write to file |

**Examples:**
```bash
wxakit dns google.com
wxakit dns google.com --type MX
wxakit dns github.com --type A
wxakit dns example.com --type TXT
wxakit dns cloudflare.com --type NS --json
wxakit dns google.com --type MX --csv --output-file mx-records.csv
```

> **Tip:** If you get "No DNS records found" with the default `ANY` type on a subdomain (e.g. `www.example.com`), try a specific type like `--type A` or `--type CNAME`.

**Returns:** Record type, name, value, TTL. JSON/CSV exports also include the raw DNS wire-format text.

---

### `ip` — IP Geolocation

Get geographic and network information for an IP address.

```bash
wxakit ip <address>
```

**Arguments:**
| Argument | Description |
|---|---|
| `address` | IPv4 or IPv6 address |

**Options:**
| Option | Short | Description |
|---|---|---|
| `--key TEXT` | `-k` | API key |
| `--json` | `-j` | Output as JSON |
| `--csv` | `-c` | Output as CSV |
| `--output-file PATH` | `-o` | Write to file |

**Examples:**
```bash
wxakit ip 8.8.8.8
wxakit ip 1.1.1.1 --json
wxakit ip 2606:4700:4700::1111
wxakit ip 8.8.8.8 --csv --output-file geo.csv
```

**Returns:** City, region, country, postal code, coordinates, timezone, ISP, connection type, ASN

---

### `available` — Domain Availability

Check whether a domain name is available to register.

```bash
wxakit available <domain>
```

**Arguments:**
| Argument | Description |
|---|---|
| `domain` | Domain name to check (e.g. `mynewstartup.io`) |

**Options:**
| Option | Short | Description |
|---|---|---|
| `--key TEXT` | `-k` | API key |
| `--json` | `-j` | Output as JSON |
| `--csv` | `-c` | Output as CSV |
| `--output-file PATH` | `-o` | Write to file |

**Examples:**
```bash
wxakit available mynewstartup.io
wxakit available example.com --json
```

**Returns:** `✓ AVAILABLE` or `✗ UNAVAILABLE`

---

### `reputation` — Domain Reputation

Score a domain's trustworthiness on a 0–100 scale with detailed test results.

```bash
wxakit reputation <domain> [--full]
```

**Arguments:**
| Argument | Description |
|---|---|
| `domain` | Domain to score |

**Options:**
| Option | Short | Description |
|---|---|---|
| `--full` | `-f` | Full analysis mode — slower but more detailed |
| `--key TEXT` | `-k` | API key |
| `--json` | `-j` | Output as JSON |
| `--csv` | `-c` | Output as CSV |
| `--output-file PATH` | `-o` | Write to file |

**Score scale:**
| Score | Rating |
|---|---|
| 75–100 | ✅ SAFE |
| 40–74 | ⚠️ SUSPICIOUS |
| 0–39 | 🚨 MALICIOUS |

**Examples:**
```bash
wxakit reputation github.com
wxakit reputation suspiciousdomain.xyz
wxakit reputation whoisxmlapi.com --full
wxakit reputation suspiciousdomain.xyz --json --output-file report.json
```

**Returns:** Composite score (0–100), rating (SAFE/SUSPICIOUS/MALICIOUS), and a table of specific test warnings with warning codes. See [warning codes](https://domain-reputation.whoisxmlapi.com/api/documentation) for the full list.

---

### `email` — Email Verification

Verify an email address for syntax, DNS/MX records, and SMTP deliverability.

```bash
wxakit email <address>
```

**Arguments:**
| Argument | Description |
|---|---|
| `address` | Email address to verify |

**Options:**
| Option | Short | Description |
|---|---|---|
| `--key TEXT` | `-k` | API key |
| `--json` | `-j` | Output as JSON |
| `--csv` | `-c` | Output as CSV |
| `--output-file PATH` | `-o` | Write to file |

**Examples:**
```bash
wxakit email user@example.com
wxakit email test@gmail.com --json
wxakit email user@company.com --csv --output-file result.csv
```

**Returns:**

| Check | Description |
|---|---|
| Format | Valid email syntax |
| DNS / MX | Domain has mail server records |
| SMTP | Mail server accepts the address |
| Free Domain | Is it a free provider (Gmail, Yahoo, etc.) |
| Disposable | Is it a disposable/temporary address |
| Catch-all | Does the server accept all addresses regardless |
| Deliverable | Overall verdict (Format + DNS + SMTP all pass) |

---

### `subdomains` — Subdomain Enumeration

List all known subdomains for a domain.

```bash
wxakit subdomains <domain> [--limit N]
```

**Arguments:**
| Argument | Description |
|---|---|
| `domain` | Domain to enumerate |

**Options:**
| Option | Short | Default | Description |
|---|---|---|---|
| `--limit N` | `-n` | `20` | Max results to display or export |
| `--key TEXT` | `-k` | | API key |
| `--json` | `-j` | | Output as JSON |
| `--csv` | `-c` | | Output as CSV |
| `--output-file PATH` | `-o` | | Write to file |

**Examples:**
```bash
wxakit subdomains github.com
wxakit subdomains github.com --limit 100
wxakit subdomains apple.com --csv --output-file apple-subs.csv
wxakit subdomains microsoft.com --limit 500 --output-file microsoft-subs.json
```

**Returns:** Subdomain, first seen date, last seen date

---

### `reverse-ip` — Reverse IP Lookup

Find all domains hosted on a given IP address.

```bash
wxakit reverse-ip <ip> [--limit N]
```

**Arguments:**
| Argument | Description |
|---|---|
| `ip` | IP address to reverse-lookup |

**Options:**
| Option | Short | Default | Description |
|---|---|---|---|
| `--limit N` | `-n` | `20` | Max results to display or export |
| `--key TEXT` | `-k` | | API key |
| `--json` | `-j` | | Output as JSON |
| `--csv` | `-c` | | Output as CSV |
| `--output-file PATH` | `-o` | | Write to file |

**Examples:**
```bash
wxakit reverse-ip 8.8.8.8
wxakit reverse-ip 93.184.216.34 --limit 100
wxakit reverse-ip 140.82.112.4 --csv --output-file domains.csv
```

**Returns:** Domain name, first seen date, last seen date

---

### `ssl` — SSL Certificate Inspection

Retrieve the full SSL/TLS certificate chain for a domain.

```bash
wxakit ssl <domain>
```

**Arguments:**
| Argument | Description |
|---|---|
| `domain` | Domain to inspect |

**Options:**
| Option | Short | Description |
|---|---|---|
| `--key TEXT` | `-k` | API key |
| `--json` | `-j` | Output as JSON |
| `--csv` | `-c` | Output as CSV |
| `--output-file PATH` | `-o` | Write to file |

**Examples:**
```bash
wxakit ssl github.com
wxakit ssl apple.com --json
wxakit ssl google.com --csv --output-file google-certs.csv
```

**Returns:** Full certificate chain (end-user → intermediate → root). For each certificate: chain position, validation type, issued to/by, validity dates, signature algorithm, public key type and size, Subject Alternative Names (SANs)

---

### `threat` — Threat Intelligence Lookup

Search the threat intelligence database for a domain, IP, URL, file hash, or CIDR range.

```bash
wxakit threat <ioc> [--limit N]
```

**Arguments:**
| Argument | Description |
|---|---|
| `ioc` | Indicator of Compromise — domain, IP, URL, hash, or CIDR |

**Options:**
| Option | Short | Default | Description |
|---|---|---|---|
| `--limit N` | `-n` | `20` | Max results to display or export |
| `--key TEXT` | `-k` | | API key |
| `--json` | `-j` | | Output as JSON |
| `--csv` | `-c` | | Output as CSV |
| `--output-file PATH` | `-o` | | Write to file |

**Threat types returned:** `phishing`, `malware`, `botnet`, `C&C`, `attack`, `spam`, `suspicious`, `tor`, `generic`

**IOC types returned:** `domain`, `IPv4`, `IPv6`, `URL`, `hash`, `CIDR`

**Examples:**
```bash
wxakit threat suspicious-domain.xyz
wxakit threat 192.168.1.1
wxakit threat https://malware-site.com/payload
wxakit threat coeurstrike.com --limit 50
wxakit threat malware.example.com --csv --output-file ioc-results.csv
```

**Returns:** Matched IOC value, IOC type, threat type (colour-coded), first seen, last seen. A clean result means no hits were found in the database.

---

### `mac` — MAC Address Vendor Lookup

Identify the manufacturer of a network device by its MAC address or OUI prefix.

```bash
wxakit mac <address>
```

**Arguments:**
| Argument | Description |
|---|---|
| `address` | Full MAC address or OUI prefix (first 3 octets) |

**Options:**
| Option | Short | Description |
|---|---|---|
| `--key TEXT` | `-k` | API key |
| `--json` | `-j` | Output as JSON |
| `--csv` | `-c` | Output as CSV |
| `--output-file PATH` | `-o` | Write to file |

**Examples:**
```bash
wxakit mac 00:1A:2B:3C:4D:5E
wxakit mac 00:1A:2B
wxakit mac 00-50-56-C0-00-01
wxakit mac 00:1A:2B:3C:4D:5E --json
```

**Returns:** Company name, MAC prefix, country, address, whether the block is private

---

### `typosquatting` — Typosquat Group Detection

Check whether a domain is part of a typosquatting group — a cluster of similarly-named domains registered on the same day, commonly used in phishing campaigns.

```bash
wxakit typosquatting <domain> [--basic] [--limit N]
```

**Arguments:**
| Argument | Description |
|---|---|
| `domain` | Domain to check |

**Options:**
| Option | Short | Default | Description |
|---|---|---|---|
| `--basic` | `-b` | off | Show group info only (1 DRS credit). Default fetches all members with WHOIS (5 DRS credits) |
| `--limit N` | `-n` | `50` | Max group members to display or export |
| `--key TEXT` | `-k` | | API key |
| `--json` | `-j` | | Output as JSON |
| `--csv` | `-c` | | Output as CSV |
| `--output-file PATH` | `-o` | | Write to file |

**Examples:**
```bash
# Full enriched lookup — shows all group members with WHOIS data (5 DRS credits)
wxakit typosquatting amoreresidences.com

# Quick check — just tells you which group it's in, not who else is in it (1 DRS credit)
wxakit typosquatting amoreresidences.com --basic

# Export all group members
wxakit typosquatting nike.com --csv --output-file typosquat-group.csv

# Show up to 200 members
wxakit typosquatting apple.com --limit 200
```

**Returns (default):** Group number, detection date, total members, and for each member: domain name, registrant, country, registrar, creation date, expiry date, IP addresses

**Returns (--basic):** Group number, detection date, total member count only

> **Credit cost note:** The default mode (`checkDomainEnriched`) costs 5 DRS credits and returns everything. The `--basic` mode (`checkDomain`) costs 1 DRS credit but only returns the group number and size — not the actual member domains.

---

### `version` — Show Version

```bash
wxakit version
```

---

## Global Help

```bash
wxakit --help
wxakit whois --help
wxakit dns --help
wxakit threat --help
# etc.
```

---

## Real-World Usage Examples

### Investigate a suspicious domain
```bash
wxakit whois suspicious-domain.xyz
wxakit reputation suspicious-domain.xyz --full
wxakit threat suspicious-domain.xyz
wxakit ssl suspicious-domain.xyz
```

### Map out a company's infrastructure
```bash
wxakit whois apple.com
wxakit domain-info apple.com --show-redacted
wxakit dns apple.com --type NS
wxakit subdomains apple.com --limit 500 --output-file apple-subs.csv
wxakit reverse-ip 17.253.144.10 --output-file apple-ip-domains.json
```

### Brand protection research
```bash
wxakit typosquatting yourcompany.com --csv --output-file typosquats.csv
wxakit available yourcompany.net
wxakit available yourcompany.io
```

### Phishing investigation
```bash
wxakit whois phishing-site.com
wxakit ip 192.0.2.1
wxakit reverse-ip 192.0.2.1 --limit 200 --output-file same-host-domains.csv
wxakit threat phishing-site.com
```

### Network device audit
```bash
wxakit mac 00:50:56:C0:00:01
wxakit mac B4:FB:E4:00:00:00
```

### Bulk export for analysis in Excel / Python
```bash
wxakit subdomains github.com --limit 1000 --csv --output-file subs.csv
wxakit threat malware.example.com --limit 100 --csv --output-file hits.csv
wxakit ssl github.com --json --output-file certs.json
```

---

## Error Reference

| Error | Meaning |
|---|---|
| `No API key provided` | Set `WXA_API_KEY` or use `--key` |
| `Invalid or missing API key` | Check your key at whoisxmlapi.com |
| `Account quota exceeded` | Your plan's query credits are exhausted |
| `Rate limit exceeded` | Too many requests — wait and retry |
| `No DNS records found` | Try `--type A` instead of default `ANY` |

---

## Credits and API Costs

| Command | API Endpoint | Typical Cost |
|---|---|---|
| `whois` | WHOIS API | 1 credit |
| `domain-info` | Domain Info API | 1 credit |
| `dns` | DNS Lookup API | 1 credit |
| `ip` | IP Geolocation API | 1 credit |
| `available` | Domain Availability API | 1 credit |
| `reputation` | Domain Reputation API | 1 credit |
| `email` | Email Verification API | 1 credit |
| `subdomains` | Subdomains Lookup API | 1 credit |
| `reverse-ip` | Reverse IP API | 1 credit |
| `ssl` | SSL Certificates API | 1 credit |
| `threat` | Threat Intelligence API | 1 credit |
| `mac` | MAC Address API | 1 credit |
| `typosquatting` (default) | checkDomainEnriched | 5 DRS credits |
| `typosquatting --basic` | checkDomain | 1 DRS credit |

---

## Python SDK

wxakit also exposes a full Python SDK for use in your own scripts and applications:

```python
from wxa import WxaClient

wxa = WxaClient(api_key="YOUR_KEY")

# Sync usage
record = wxa.whois.get("github.com")
print(record.whois_record.registrant.organization)

geo = wxa.ip.geolocation.get("8.8.8.8")
print(geo.location.city)

# Async usage
import asyncio
from wxa import AsyncWxaClient

async def main():
    async with AsyncWxaClient(api_key="YOUR_KEY") as wxa:
        whois, geo, threat = await asyncio.gather(
            wxa.whois.get("github.com"),
            wxa.ip.geolocation.get("8.8.8.8"),
            wxa.security.threat_intelligence.get("malware.example.com"),
        )

asyncio.run(main())
```

See the full SDK documentation for all available methods and models.

---

## License

MIT — see [LICENSE](LICENSE)

## Data provided by

[WhoisXML API](https://www.whoisxmlapi.com) — get your free API key at [whoisxmlapi.com](https://www.whoisxmlapi.com)
