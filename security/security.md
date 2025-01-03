# Security

## Detecting Fake/Spoofed Emails

Spoofed emails are the primary delivery vector for the attacks in this course. Knowing how to detect them is just as important as knowing how to send them.

### Check the email headers

Every email has full header information that most clients hide by default. The headers show the actual sending path.

**In Gmail:** three dots → "Show original"
**In Outlook:** File → Properties
**In Apple Mail:** View → Message → All Headers

What to look for:

```
Received: from mail.legitimatedomain.com (mail.legitimatedomain.com [IP])
# The Received chain shows every server the email passed through
# If it claims to be from @apple.com but came from a random hosting IP — spoofed

Return-Path: <actualaddress@someserver.com>
# Often different from the From: address in spoofed emails
```

### SPF, DKIM, DMARC results

The headers also show authentication results:

```
Authentication-Results: mx.google.com;
  spf=fail (google.com: domain of sender@fakesender.com does not designate SENDING_IP as permitted sender)
  dkim=fail
  dmarc=fail
```

`spf=fail` means the email came from a server not authorized to send for that domain — almost certainly spoofed.

Online checker: `https://mxtoolbox.com/EmailHeaders.aspx` — paste the headers and it highlights issues.

### Red flags to train users on

- Urgency ("Your account will be suspended in 24 hours")
- Generic greeting ("Dear Customer" instead of your name)
- Unexpected attachment or link
- From address doesn't match display name
- Hover over links — the URL doesn't match where it claims to go

---

## How to Protect Against BeEF & Other Browser Exploits

### Keep browser and extensions updated

Most browser exploits target known vulnerabilities. Patching removes the attack surface.

```
Chrome/Edge: Settings → About → updates automatically
Firefox: Settings → General → Firefox Updates
```

### Disable JavaScript for untrusted sites

BeEF's hook is JavaScript. If JavaScript is disabled, the hook can't run.

```
Firefox: uBlock Origin → click the JS button for a site to block scripts
Chrome: Settings → Privacy and Security → Site Settings → JavaScript → Block
```

Too aggressive for daily use — but for high-risk browsing, consider the **NoScript** extension (Firefox) which blocks all JavaScript by default and lets me whitelist trusted sites.

### Content Security Policy (CSP)

For website owners/developers: a proper CSP header prevents injection of external scripts:

```
Content-Security-Policy: script-src 'self' https://trusted.cdn.com;
```

This blocks BeEF's hook from loading even if it's injected into the HTML.

### Browser isolation

Run untrusted browsing in a sandboxed browser or VM. Even if BeEF hooks the sandboxed browser, it can't access the real system's cookies or passwords.

---

## Detecting Trojans Manually

### Windows — check startup entries

```powershell
# Registry run keys
reg query HKCU\Software\Microsoft\Windows\CurrentVersion\Run
reg query HKLM\Software\Microsoft\Windows\CurrentVersion\Run

# Scheduled tasks
schtasks /query /fo LIST | findstr "Task Name"

# Services
sc query type= all | findstr "SERVICE_NAME"
```

### Windows — network connections

```cmd
netstat -b       # show connections with the owning executable
# Any process making outbound connections on unusual ports is suspicious
```

### Windows — running processes

```powershell
Get-Process | Select-Object Name, Id, Path | Sort-Object Name
# Look for processes with no path (running from memory) or unusual locations
```

### Linux — check persistence locations

```bash
crontab -l                           # user crontab
cat /etc/crontab                     # system crontab
ls /etc/cron.*                       # periodic jobs
ls ~/.config/autostart/              # desktop autostart
ls ~/.bashrc                         # check for added lines
systemctl list-units --type=service  # all services
```

### macOS — check LaunchAgents/Daemons

```bash
ls ~/Library/LaunchAgents/           # user-level agents
ls /Library/LaunchAgents/            # system-level agents
ls /Library/LaunchDaemons/           # root-level daemons

# View a suspicious plist
cat ~/Library/LaunchAgents/suspicious.plist
# Check the ProgramArguments key — what does it actually run?
```

---

## Detecting Trojans Using a Sandbox

A sandbox runs a suspicious file in an isolated environment and records everything it does. No need to know what's inside — just run it and read the report.

### Online sandboxes

| Tool | URL | Notes |
|---|---|---|
| Any.run | `https://any.run` | Interactive — I can click inside the VM |
| VirusTotal | `https://virustotal.com` | 70+ AV engines + behavioral analysis |
| Hybrid Analysis | `https://hybrid-analysis.com` | Detailed behavioral report |
| Triage | `https://tria.ge` | Fast, good for bulk analysis |
| Joe Sandbox | `https://joesandbox.com` | Deep behavioral analysis |

> Do NOT submit samples from real engagements to public sandboxes — they become publicly visible.

### What the report shows

- **Processes created** — did it spawn cmd.exe, powershell.exe, or other suspicious processes?
- **Network connections** — what IPs/domains did it connect to?
- **Files written** — did it drop other files? Where?
- **Registry modifications** — did it add persistence?
- **API calls** — low-level view of what the code actually did

If any of these look suspicious, the file is almost certainly malicious.

### Offline sandbox

For sensitive files I don't want to share publicly:

```bash
# Cuckoo Sandbox — self-hosted
sudo apt install cuckoo
cuckoo submit suspicious.exe
# Reports at http://localhost:8000
```

---


_@kayShahbaaz (kayn0x)_
