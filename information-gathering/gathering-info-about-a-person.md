# Information Gathering - Gathering Info About A Person

## Discovering Websites, Links & Social Networking Accounts

When targeting a specific individual, I want to map their online presence — every account, every post, every connection.

### Starting points

- Full name (from LinkedIn, company website, email signature)
- Email address (from WHOIS, theHarvester, Hunter.io)
- Username (if I find one account, check the same username on other platforms)

### Username OSINT

```bash
# sherlock — checks a username across 300+ platforms
sudo apt install sherlock
sherlock targetusername

# Or use the web version: https://sherlock-project.github.io
```

### Manual search

```
Google: "John Smith" site:linkedin.com
Google: "John Smith" "targetcompany.com"
Google: "john.smith@targetcompany.com"
Google: "John Smith" filetype:pdf   # resumes, published papers
```

### Social platforms to check manually

- LinkedIn — professional history, skills, connections, posts
- Twitter/X — personal opinions, habits, who they interact with
- Facebook — personal life, family, location, check-ins
- Instagram — photos, location metadata, lifestyle
- GitHub — technical skills, projects, sometimes credentials accidentally committed

---

## Discovering Twitter Friends & Associated Accounts

Twitter/X is valuable because people are more candid there than on LinkedIn.

### What to look for

- Who they follow and who follows them back — inner circle, colleagues, family
- Mentions (@username) — who they regularly interact with
- Retweets and likes — interests, beliefs, habits
- Location tags or references to places they visit
- Complaints about software or services they use (useful for pretext)

### Tools

```bash
# twint — scrape Twitter without API limits (may need maintenance updates)
pip3 install twint
twint -u targetusername --followers
twint -u targetusername --following
twint -u targetusername -s "password"   # search their tweets for a keyword
```

In Maltego: add a Twitter entity → run "To Twitter Affiliates" or "To Followers" transforms.

---

## Discovering Emails of The Target's Friends

Once I have the target's social graph, I can extract emails for their associates — useful for:
- Impersonating someone the target trusts
- Targeting a weaker link in the same organization

### Methods

**From LinkedIn connections:**
If I know the email format for the company, I can generate addresses for every connection I find on LinkedIn:

```python
# Example: format is firstname.lastname@company.com
connections = ["Alice Johnson", "Bob Chen", "Carol Martinez"]
format = "{first}.{last}@company.com"

for name in connections:
    parts = name.lower().split()
    email = f"{parts[0]}.{parts[1]}@company.com"
    print(email)
```

**From social posts:**
People sometimes post their email addresses publicly — in bio, in posts asking people to reach out, in conference talks listed on YouTube, in GitHub profile or commit history.

**From data breach databases:**
Sites like HaveIBeenPwned show which breaches an email address appeared in. Third-party breach databases (used by security researchers) may contain the actual leaked data.

---

## Analysing The Gathered Info & Building An Attack Strategy

After mapping the target as a person, I have:
- Their full name and job title
- Their email address
- Their social accounts and posting habits
- Names and contacts of people they trust
- Software and services they use
- Personal details (interests, family, location patterns)

### Building the pretext

A convincing pretext uses real details:

```
Generic:  "Your account has been compromised. Click here to verify."
          → Gets ignored or flagged

Targeted: "Hi [real name], I'm [name of real colleague they follow on Twitter].
           I saw you're using [tool they mentioned in a post] — we had the same
           issue last week and IT sent around this security notice.
           [link to phishing page styled as IT notice]"
           → Much more convincing
```

### Identifying the weakest link

The target's friends and colleagues are often easier to compromise than the target themselves. Compromise a trusted contact first, then use their legitimate account to reach the actual target. A message from a real contact's real account bypasses all social suspicion.

---


_@kayShahbaaz (kayn0x)_
