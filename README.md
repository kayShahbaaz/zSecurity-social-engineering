# zSecurity - Social Engineering

Personal study notes for the zSecurity Social Engineering & Malware course. Covers OSINT, Windows/macOS/Linux malware creation, delivery methods, post-exploitation, and defenses.

> These notes are for learning and ethical/authorized security testing only.

---

## Repo Structure
```
zSecurity-social-engineering/
│
├── README.md
│
├── preparation/
│   ├── lab-setup.md
│   └── linux-basics.md
│
├── information-gathering/
│   ├── intro-to-information-gathering.md
│   ├── gathering-info-company-website.md
│   └── gathering-info-about-a-person.md
│
├── windows-malware/
│   ├── windows-malware-intro.md
│   ├── generating-undetectable-backdoors.md
│   ├── spying.md
│   ├── enhancing-malware.md
│   └── creating-trojans.md
│
├── macos-and-linux-malware/
│   ├── macos-malware.md
│   └── linux-malware.md
│
├── delivery-methods/
│   └── delivery-methods.md
│
├── outside-local-network/
│   └── outside-local-network.md
│
├── post-exploitation/
│   ├── post-exploitation-intro.md
│   ├── post-exploitation-meterpreter.md
│   └── post-exploitation-empire.md
│
└── security/
    └── security.md
```

## Brief Overview

### Preparation
- [Lab Setup](./preparation/lab-setup.md)
  - Lab Overview & Needed Software
  - Initial Preparation
  - Installing Kali Linux on Windows, macOS (Intel & Silicon), Linux

- [Linux Basics](./preparation/linux-basics.md)
  - Kali Linux Basics
  - The Linux Terminal & Basic Linux Commands

---

### Information Gathering
- [Introduction to Information Gathering](./information-gathering/intro-to-information-gathering.md)

- [Gathering Info About A Company / Website](./information-gathering/gathering-info-company-website.md)
  - Maltego Overview
  - Discovering Domain Info & Emails Associated With Target
  - Discovering Information About Hosting Company, Support Team & Admin Email
  - Discovering Files, Links, Websites & Other Companies Related To Target
  - Using The Gathered Info To Build An Attack Strategy

- [Gathering Info About A Person](./information-gathering/gathering-info-about-a-person.md)
  - Discovering Websites, Links & Social Networking Accounts
  - Discovering Twitter Friends & Associated Accounts
  - Discovering Emails of The Target's Friends
  - Analysing The Gathered Info & Building An Attack Strategy

---

### Windows Malware
- [Windows Malware Introduction](./windows-malware/windows-malware-intro.md)
  - Introduction to Windows Malware
  - Installing Windows As a Virtual Machine

- [Generating Undetectable Backdoors](./windows-malware/generating-undetectable-backdoors.md)
  - Backdoors and Payloads Basics
  - Creating Your Own Backdoor
  - Listening for Backdoor Connections
  - Hacking Windows 11 Using Your Own Backdoor
  - Introduction to The Fat Rat
  - Generating An Undetectable Backdoor - Method 2
  - Introduction to Empire
  - Creating a Windows Powershell Stager & Hacking Windows 10
  - Modifying Backdoor Source To Bypass All Anti-virus Programs

- [Spying](./windows-malware/spying.md)
  - Introduction to Keyloggers
  - Creating A Remote Keylogger
  - Using A Remote Keylogger To Capture Key Strikes Including Passwords
  - Password Recovery Basics
  - Recovering Saved Passwords From Local Machine
  - Recovering Saved Passwords From A Remote Machine

- [Enhancing Malware](./windows-malware/enhancing-malware.md)
  - Bypassing All Anti-Virus Programs By Modifying Hex Values
  - Download & Execute Payload
  - Creating The Perfect Spying Tool

- [Creating Trojans](./windows-malware/creating-trojans.md)
  - Embedding Malware With Any File Type Like An Image Or PDF
  - Running Malware Silently In The Background
  - Changing Trojan's Icon
  - Spoofing File Extension from .exe to anything else
  - Download & Execute Payload (Method 2)
  - Embedding Malware With Any File Type (Method 2)
  - Embedding a Backdoor in Microsoft Office Document
  - Embedding Any Malware in a Microsoft Office Document

---

### macOS & Linux Malware
- [Apple Mac OS Malware](./macos-and-linux-malware/macos-malware.md)
  - Introduction
  - Hacking Mac OS X Using A Meterpreter Backdoor
  - Hacking Mac OS X Using An Empire Stager
  - Converting Basic Backdoor To An Executable
  - Embedding A Normal File With Backdoor
  - Generating a Basic Trojan For Mac OS X
  - Changing Trojan's Icon
  - Configuring The Trojan To Run Silently

- [Linux Malware](./macos-and-linux-malware/linux-malware.md)
  - Installing Ubuntu As a Virtual Machine
  - Hacking Into Linux-Like Systems Using One Command
  - More Advanced Linux Backdoor
  - Using A Remote Keylogger To Capture Key Strikes
  - Recovering Saved Passwords From A Local Machine
  - Execute & Report Payload
  - Recovering Saved Passwords From A Remote Machine
  - Embedding Malware in a Legitimate Linux Package (Parts 1 & 2)
  - Backdooring Android Apps

---

### Delivery Methods
- [Delivery Methods](./delivery-methods/delivery-methods.md)
  - Introduction
  - Mail Delivery — Setting up an SMTP Server
  - Mail Delivery — Spoofing Emails
  - Mail Delivery — Spoofing Email Name
  - Mail Delivery — Spoofing Emails Method 2
  - Hacking OS X & Linux Using Pure Social Engineering Without Sending Any Files
  - Creating A Replica Of Any Website / Login Page
  - Stealing Login Info Using A Fake Login Page
  - BeEF Overview & Basic Hook Method
  - Injecting BeEF's Hook In Any Webpage
  - URL Manipulation
  - Luring Targets Into Accessing Malware Without Direct Interaction
  - Basic BeEF Commands
  - Stealing Credentials Using A Fake Login Prompt
  - Hacking Windows 10, Mac OS X, and Linux Using Fake Updates

---

### Using Attacks Outside The Local Network
- [Outside Local Network](./outside-local-network/outside-local-network.md)
  - Overview of the Setup
  - Generating a Backdoor That Works Outside the Network
  - Configuring The Router To Forward Connections To Kali
  - Using BeEF Outside The Network

---

### Post Exploitation
- [Post Exploitation — Meterpreter & Empire](./post-exploitation/post-exploitation-meterpreter.md)
  - Introduction & Upgrading Shell to Meterpreter/Empire
  - Meterpreter Basics
  - File System Commands
  - Maintaining Access (Persistence)
  - Spying — Keystrikes & Screenshots
  - Pivoting — Theory
  - Pivoting — Exploiting Devices on The Same Network
  - Controlling Android Phone
  - Maintaining Access On OS X
  - Empire — Basics Of Agents
  - Empire — File System Commands
  - Empire — Upload & Execute Shell Commands
  - Empire — Injecting a Backdoor In a System Process
  - Empire — 2 Methods to Escalating Privileges On OS X
  - Empire — Maintaining Access On OS X

---

### Security
- [Security](./security/security.md)
  - Detecting Fake/Spoofed Emails
  - How to Protect Against BeEF & Other Browser Exploits
  - Detecting Trojans Manually
  - Detecting Trojans Using a Sandbox

---

**@kayShahbaaz (kayn0x)**
