# Information Gathering - Gathering Info About A Company / Website

## Maltego Overview

Maltego is a graphical OSINT tool that maps relationships between entities — domains, IPs, emails, people, social accounts, organizations. It visualizes everything as a node graph, making it easy to spot connections.

```bash
# Launch
maltego
# Register for a free account at paterva.com on first run
# Community Edition is free with rate-limited transforms
```

### Core concepts

| Term | Meaning |
|---|---|
| Entity | A node — domain, email, IP, person, etc. |
| Transform | An action that discovers new entities from an existing one |
| Graph | The full map of all discovered relationships |

### Basic workflow

1. Add a domain entity (e.g. `targetcompany.com`)
2. Right-click → Run All Transforms
3. Maltego queries DNS, WHOIS, search engines, social platforms
4. New nodes appear — emails, subdomains, IP addresses, related domains, people
5. Run transforms on the new nodes to go deeper

The graph grows outward. Each new entity is a potential attack vector.

---

## Discovering Domain Info & Emails Associated With Target

### WHOIS lookup

```bash
whois targetcompany.com
```

Returns: registrant name, email, organization, registrar, nameservers, registration/expiry dates.

The registrant email is valuable — it's often a real person's address and can be used for spear phishing or further OSINT.

### theHarvester

```bash
# Scrapes multiple sources for emails, subdomains, IPs
theHarvester -d targetcompany.com -b all

# Specific sources
theHarvester -d targetcompany.com -b google
theHarvester -d targetcompany.com -b linkedin
```

### Hunter.io

```
https://hunter.io/domain-search
```

Enter the domain — returns all emails Hunter has found for it, plus the email format pattern (e.g. `{first}.{last}@company.com`). Once I know the format, I can guess addresses for any employee I find on LinkedIn.

### DNS records

```bash
dig targetcompany.com ANY    # all records
dig targetcompany.com MX     # mail servers
dig targetcompany.com TXT    # SPF, DKIM, verification strings
dig targetcompany.com NS     # nameservers
```

---

## Discovering Information About Hosting Company, Support Team Emails & Admin Email

### Identify the hosting provider

```bash
# Get the IP
dig targetcompany.com A

# Look up the IP owner
whois <IP address>
# The "OrgName" or "netname" field shows the hosting provider
```

Online tools: `https://ipinfo.io/<IP>`, `https://www.ip2location.com`

### Find the hosting provider's abuse and support contact

The WHOIS result for the IP block includes:
- `OrgAbuseEmail` — abuse contact for the hosting provider
- `OrgTechEmail` — technical contact

These are useful for social engineering pretexts — I can impersonate the hosting provider's support team.

### Admin email from domain registration

The WHOIS record for the domain itself often has:
- `Registrant Email` — domain owner
- `Admin Email` — administrative contact
- `Tech Email` — technical contact

Some registrars hide these with WHOIS privacy services. In that case, the registrar contact shows instead.

---

## Discovering Files, Links, Websites & Other Companies Related To Target

### Google dorking

Google search operators to find things that aren't obviously linked from the main site:

```
site:targetcompany.com filetype:pdf        # all PDFs on the domain
site:targetcompany.com filetype:xls        # spreadsheets
site:targetcompany.com inurl:admin         # admin pages
site:targetcompany.com "password"          # pages mentioning password
"targetcompany.com" -site:targetcompany.com  # mentions of the domain elsewhere
```

### Wayback Machine

Old versions of the site may contain links, employee names, or content that's been removed:

```
https://web.archive.org/web/*/targetcompany.com
```

### Shodan

Shodan indexes internet-connected devices. Search for the company's IP range:

```
https://www.shodan.io
org:"Target Company Inc"
net:TARGET_IP_RANGE
```

Returns: open ports, running services, software versions, geolocation.

### LinkedIn for related companies

Search for the company on LinkedIn. The "People" tab shows employees — including their roles, tenure, and connections to other companies. The "Jobs" section reveals what technologies they're hiring for (stack disclosure).

---

## Using The Gathered Info To Build An Attack Strategy

After collecting everything, I organize it into an attack plan.

### What to look for

- **Entry points** — who are the likely targets? IT staff, executives, finance, HR?
- **Pretext** — what story makes sense? A vendor, a service they use, IT support, a recruiter?
- **Delivery vector** — email? LinkedIn message? Phone call? USB drop?
- **Payload** — what am I trying to achieve? Credential theft, backdoor, data exfiltration?

### Example analysis

```
Target: Mid-size accounting firm
Found:  
  - 3 employees on LinkedIn (including IT manager's name and email format)
  - They use QuickBooks and Dropbox (from job postings)
  - Their mail server runs on Office 365 (MX record → microsoft.com)
  - WHOIS shows domain registered 8 years ago, registrant email hidden

Attack plan:
  Pretext: Microsoft 365 security alert requiring re-authentication
  Target:  IT manager (found full name + guessed email from format)
  Delivery: Spoofed email from microsoft-security@alerts-microsoft.com
  Payload:  Link to Evilginx phishing page capturing O365 session token
```

The more specific the pretext, the higher the success rate.

---


_@kayShahbaaz (kayn0x)_
