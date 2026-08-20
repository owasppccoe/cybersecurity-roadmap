# 🛡️ Cybersecurity Learning Roadmap
### An OWASP Student Chapter Guide for Absolute Beginners

This roadmap is designed for anyone starting with **zero prior background** in cybersecurity, Linux, networking, or programming — whether you're a student, a self-taught learner, or a career-switcher. It follows a realistic, sustainable progression, not a list of tools to memorize.

```
Explore → Build Foundations → Security Fundamentals → Practice Hands-On →
Start CTFs → Compete → Document → Specialize → Build Projects → Certify → Career
```

**Guiding principle:** `Understanding > Practical Skill > Problem Solving > Documentation > Certification`

---

## Table of Contents

- [Phase 0 — Introduction & Exploration](#phase-0--introduction--exploration)
- [Phase 1 — Computer & Networking Foundations](#phase-1--computer--networking-foundations)
- [Phase 2 — Operating System Fundamentals](#phase-2--operating-system-fundamentals)
- [Phase 3 — Web & Programming Fundamentals](#phase-3--web--programming-fundamentals)
- [Phase 4 — Cybersecurity Fundamentals](#phase-4--cybersecurity-fundamentals)
- [Phase 5 — Hands-On Learning](#phase-5--hands-on-learning)
- [TryHackMe Free Room Directory (2026)](#tryhackme-free-room-directory-2026)
- [Phase 6 — Introduction to CTFs](#phase-6--introduction-to-ctfs)
- [Phase 7 — CTF Learning Progression](#phase-7--ctf-learning-progression)
- [Phase 8 — Write-ups & Documentation](#phase-8--write-ups--documentation)
- [Phase 9 — Community & Competitions](#phase-9--community--competitions)
- [Phase 10 — Projects & Portfolio](#phase-10--projects--portfolio)
- [Phase 11 — Certifications](#phase-11--certifications)
- [Phase 12 — Specialization](#phase-12--specialization)
- [Phase 13 — Career Development](#phase-13--career-development)
- [Learning Philosophy](#learning-philosophy)
- [Master Visual Roadmap](#master-visual-roadmap)
- [Consolidated Resource Library](#consolidated-resource-library)

**Legend used throughout:** 🟢 Mandatory foundation · 🟡 Recommended · 🔵 Optional / later stage · 🔴 Advanced (not for beginners yet)

---

## Phase 0 — Introduction & Exploration

### What is Cybersecurity?

Cybersecurity is the practice of protecting computers, networks, applications, and data from unauthorized access, damage, theft, or disruption. It exists because almost everything valuable — money, identity, infrastructure, communication — now lives on digital systems, and those systems can be attacked.

**What needs protection:**
- Personal and financial data
- Business and government systems
- Critical infrastructure (power grids, hospitals, transport)
- Software applications and APIs
- Networks and connected devices (IoT)

**Why it matters (real-world examples of impact):**
- Data breaches exposing millions of user records
- Ransomware shutting down hospitals and companies for days
- Phishing leading to financial fraud
- Supply-chain attacks compromising trusted software
- Nation-state attacks on critical infrastructure

### Ethical & Legal Boundaries — Read This Before Anything Else

- 🟢 Only test systems you **own** or have **explicit written permission** to test.
- 🟢 Practicing on CTF platforms, labs, and intentionally vulnerable machines is legal and encouraged.
- 🟢 Unauthorized access to systems is illegal in virtually every country, even "just looking."
- 🟢 **Responsible disclosure**: if you ever find a real vulnerability, report it privately to the affected organization (or through a bug bounty program) instead of exploiting or exposing it publicly.
- 🟢 "Ethical hacking" means hacking with permission and a defensive/protective intent — this is a mindset, not just a job title.

### Explore the Domains (Don't Choose Yet)

Cybersecurity is much bigger than "hacking." Below are the major domains. At this stage, you are **only exploring** — do not commit to one.

```mermaid
mindmap
  root((Cybersecurity))
    Offensive
      Penetration Testing
      Red Team
    Application Security
      Web Security
      API Security
    Defensive
      Blue Team
      SOC / Security Operations
      Incident Response
    Investigative
      Digital Forensics
      Malware Analysis
      Reverse Engineering
    Infrastructure
      Network Security
      Cloud Security
      IoT / Embedded Security
    Strategic
      GRC
      Threat Intelligence
    Theoretical
      Cryptography
```

> **Message for this phase:** Explore the field first. Build common foundations. Specialize later (Phase 12). Trying to pick "red team vs blue team" in your first month is like choosing a medical specialty before finishing basic biology.

### 📚 Resources — Getting Oriented

| Resource | Type | Cost |
|---|---|---|
| [OWASP.org](https://owasp.org) | Foundation site — projects, chapters, Top 10 lists | Free |
| [Google Cybersecurity Certificate](https://www.coursera.org/professional-certificates/google-cybersecurity) (Coursera) | Beginner-friendly overview course | Free to audit / Paid for certificate |
| [IBM Cybersecurity Fundamentals](https://www.coursera.org/professional-certificates/ibm-cybersecurity-analyst) (Coursera) | Broad domain overview | Free to audit / Paid for certificate |
| [Cybrary](https://www.cybrary.it) | Intro courses across all domains | Free tier + Paid tier |
| [Krebs on Security](https://krebsonsecurity.com) | Real-world breach reporting, builds intuition | Free |
| [The Hacker News](https://thehackernews.com) | Daily security news | Free |
| [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) | Understand how organizations think about risk | Free |

---

## Phase 1 — Computer & Networking Foundations

You cannot secure — or break — what you don't understand. This phase builds the base every other domain sits on.

### 🟢 Computer Fundamentals
- CPU, RAM, storage — how a computer actually runs a program
- Processes and memory
- Filesystems (how data is organized on disk)
- What an operating system does
- Basic computer architecture (just enough to understand later topics like buffer overflows)

### 🟢 Networking Fundamentals

Treat this as its own mini-roadmap — almost every security domain depends on it.

```mermaid
flowchart LR
    A[What is a Network?] --> B[LAN vs WAN]
    B --> C[IP Addressing<br/>Public vs Private]
    C --> D[MAC Addresses]
    D --> E[Ports & Protocols]
    E --> F[TCP vs UDP]
    F --> G[DNS & DHCP]
    G --> H[HTTP / HTTPS]
    H --> I[Routing & NAT]
    I --> J[Firewalls]
    J --> K[OSI Model]
    K --> L[TCP/IP Model]
```

### 📚 Resources — Computer & Networking Fundamentals

| Resource | Type | Cost |
|---|---|---|
| [CS50 (Harvard, edX)](https://cs50.harvard.edu/x/) | Best general computer science foundation course available | Free (paid certificate optional) |
| [Nand2Tetris](https://www.nand2tetris.org) | Build a computer from logic gates up — deep architecture intuition | Free |
| [Professor Messer's Network+ Course](https://www.professormesser.com/network-plus/n10-009/n10-009-training-course/) | Full networking course, maps to Network+ syllabus | Free (paid study notes/practice exams optional) |
| [Cisco Networking Academy](https://www.netacad.com) | Structured networking course with labs | Free |
| [TryHackMe — "Networking" / "Pre Security" paths](https://tryhackme.com) | Guided, hands-on networking basics | Free tier + Paid subscription |
| [CompTIA Network+ (official)](https://www.comptia.org/certifications/network) | Industry-recognized networking certification & study material | Paid |
| *Computer Networking: A Top-Down Approach* (Kurose & Ross) | Standard university networking textbook | Paid (often available via library) |

---

## Phase 2 — Operating System Fundamentals

### 🟢 Linux — Learn the OS, Not "a hacking distro"

Start with a **normal Linux distribution** (Ubuntu/Debian in a VM) to learn fundamentals. Kali Linux comes **later**, once you actually need its pre-installed tools.

Topics:
- Filesystem hierarchy and navigation
- Files, directories, permissions
- Users and groups
- Processes and services
- Package management (`apt`, etc.)
- Environment variables
- Basic networking commands
- SSH

**Core commands to practice until second nature:**
```
ls   cd   pwd   cat   cp   mv   rm   mkdir
grep find chmod chown ps   top  curl wget ssh
```

> Do not install Kali Linux as your first operating system. Learn Linux fundamentals on a standard distro first, then move to Kali (or Parrot OS) once you understand what its tools are for.

### 🟡 Windows Fundamentals

Most enterprise environments (and much of blue-team/DFIR work) run on Windows.

- Windows architecture basics
- Users and permissions
- Processes and services
- Event logs
- Basic PowerShell
- Windows networking

### 📚 Resources — Linux

| Resource | Type | Cost |
|---|---|---|
| [OverTheWire — Bandit](https://overthewire.org/wargames/bandit/) | Learn Linux commands through a hands-on wargame | Free |
| [Linux Journey](https://linuxjourney.com) | Structured, beginner-friendly Linux curriculum | Free |
| *The Linux Command Line* by William Shotts | Full beginner-to-advanced book, official free PDF available | Free |
| [TryHackMe — "Linux Fundamentals" path](https://tryhackme.com) | Guided, hands-on Linux basics | Free tier + Paid subscription |
| [Linux Foundation — Introduction to Linux (LFS101)](https://training.linuxfoundation.org/training/introduction-to-linux/) | Official structured course | Free to audit / Paid certificate |

### 📚 Resources — Windows

| Resource | Type | Cost |
|---|---|---|
| [Microsoft Learn — Windows fundamentals](https://learn.microsoft.com/en-us/training/) | Official, structured, beginner-friendly | Free |
| [TryHackMe — "Windows Fundamentals" rooms](https://tryhackme.com) | Hands-on Windows basics | Free tier + Paid subscription |
| [Microsoft Learn — PowerShell fundamentals](https://learn.microsoft.com/en-us/powershell/scripting/learn/ps101/00-introduction) | Official PowerShell intro | Free |
| Pluralsight Windows/PowerShell courses | Deeper structured video courses | Paid |

---

## Phase 3 — Web & Programming Fundamentals

### 🟢 Web Fundamentals — Before Any Web Hacking

> **Do not start learning SQL Injection before understanding SQL and how web applications actually work.**

- Client-server model
- HTTP requests and responses, methods, headers
- Cookies and sessions
- Authentication vs. authorization
- APIs (REST basics)
- HTML basics
- JavaScript basics
- Databases and SQL basics

### 🟢 Programming & Scripting

The goal is **practical scripting for security work**, not becoming a software engineer.

```mermaid
flowchart LR
    P[Python — Core Language] --> B[Bash — Linux Automation]
    B --> W[PowerShell — Windows Automation]
    W --> C["C Basics (optional, later)"]
```

**Python** — variables, data types, conditionals, loops, functions, lists, dictionaries, file handling, modules, basic automation, making HTTP requests.

**Bash** — command chaining, basic scripting, Linux automation.

**PowerShell** — basic automation for Windows environments.

**🔵 C Basics (optional, later)** — memory, pointers, stack, heap, buffers. Useful specifically for reverse engineering, malware analysis, and binary exploitation. Not required for web security or SOC paths.

### 📚 Resources — Web Fundamentals

| Resource | Type | Cost |
|---|---|---|
| [MDN Web Docs](https://developer.mozilla.org) | The definitive reference for HTML, CSS, JS, HTTP | Free |
| [freeCodeCamp](https://www.freecodecamp.org) | Full web development curriculum with certifications | Free |
| [PortSwigger Web Security Academy — "How web applications work"](https://portswigger.net/web-security) | Explains request/response, sessions, auth before exploitation | Free |
| [SQLBolt](https://sqlbolt.com) | Interactive SQL basics — do this before SQL injection | Free |

### 📚 Resources — Programming & Scripting

| Resource | Type | Cost |
|---|---|---|
| [CS50P — Introduction to Programming with Python (Harvard)](https://cs50.harvard.edu/python/) | Excellent structured Python course | Free (paid certificate optional) |
| *Automate the Boring Stuff with Python* by Al Sweigart | Practical, security-relevant Python, full text online | Free online / Paid print |
| [freeCodeCamp — Python for Everybody](https://www.freecodecamp.org) | Beginner Python course | Free |
| [Learn Shell / Bash scripting (learnshell.org)](https://www.learnshell.org) | Interactive Bash basics | Free |
| [Microsoft Learn — PowerShell 101](https://learn.microsoft.com/en-us/powershell/scripting/learn/ps101/00-introduction) | Structured PowerShell scripting course | Free |
| [Codecademy](https://www.codecademy.com) | Interactive Python/Bash courses | Free tier + Paid Pro |
| Udemy: "100 Days of Code — Python" or similar | Deep, project-based Python course | Paid (frequent discounts) |

---

## Phase 4 — Cybersecurity Fundamentals

With technology foundations in place, learn the core concepts that every security domain builds on.

```mermaid
flowchart TD
    CIA["CIA Triad<br/>Confidentiality · Integrity · Availability"] --> AAA["AAA<br/>Authentication · Authorization · Accounting"]
    AAA --> CRYPTO["Encryption, Encoding, Hashing<br/>Symmetric vs Asymmetric · Digital Signatures"]
    CRYPTO --> RISK["Vulnerabilities · Exploits · Threats · Risk"]
    RISK --> DEF["Attack Surface · Common Attack Types · Defense in Depth"]
```

| Concept | Beginner-friendly explanation |
|---|---|
| CIA Triad | The three goals of security: keep data private, unaltered, and available |
| Authentication | Proving who you are (password, MFA) |
| Authorization | What you're allowed to do once verified |
| Encoding | Reversible transformation (e.g., Base64) — **not** security |
| Hashing | One-way transformation used for integrity/passwords |
| Encryption | Reversible transformation that requires a key to reverse |
| Vulnerability | A weakness that could be exploited |
| Exploit | A method that takes advantage of a vulnerability |
| Attack Surface | Everything an attacker could potentially target |
| Defense in Depth | Multiple layered security controls, not one single wall |

### 📚 Resources — Security Fundamentals

| Resource | Type | Cost |
|---|---|---|
| [Professor Messer's Security+ Course](https://www.professormesser.com/security-plus/sy0-701/sy0-701-training-course/) | Full video course covering core security concepts | Free (paid study notes/practice exams optional) |
| [ISC2 Certified in Cybersecurity (CC) free course](https://www.isc2.org/certifications/cc) | Official free training + free exam voucher (limited-time offers) | Free |
| [OWASP Top 10](https://owasp.org/www-project-top-ten/) | The single most important list of web risk categories to know | Free |
| [NIST Glossary / Cybersecurity Framework](https://csrc.nist.gov/glossary) | Authoritative definitions for terminology | Free |
| CompTIA Security+ official study guide | Deeper structured prep | Paid |

---

## Phase 5 — Hands-On Learning

Move from theory to guided practice, then gradually to independent problem-solving.

```mermaid
flowchart LR
    A[Guided Learning] --> B[Semi-Guided Labs] --> C[Independent Problem Solving]
```

### 🟢 Beginner Platforms (start here, mostly free)

| Platform | Best for | Cost |
|---|---|---|
| [**TryHackMe**](https://tryhackme.com) | Guided, structured cybersecurity learning paths | Free tier + Paid subscription (unlocks more rooms) |
| [**OverTheWire (Bandit)**](https://overthewire.org/wargames/bandit/) | Linux fundamentals and problem-solving | Free |
| [**PortSwigger Web Security Academy**](https://portswigger.net/web-security) | Deep, hands-on web security (industry standard) | Free |
| [**picoCTF**](https://picoctf.org) | Beginner-friendly CTF challenges, great starting competition | Free |
| [**Root-Me**](https://www.root-me.org) | Broad set of security challenges across categories | Free (some paid perks) |
| [**Hacker101**](https://www.hacker101.com) (by HackerOne) | Web hacking course + free CTF, built for bug bounty beginners | Free |
| [**OWASP Juice Shop**](https://owasp.org/www-project-juice-shop/) | Intentionally vulnerable web app to practice on locally | Free |
| [**DVWA — Damn Vulnerable Web Application**](https://github.com/digininja/DVWA) | Classic self-hosted vulnerable app for web basics | Free |

### 🟡 Intermediate Platforms (move here after fundamentals + beginner labs)

| Platform | Best for | Cost |
|---|---|---|
| [**Hack The Box**](https://www.hackthebox.com) | Realistic vulnerable machines | Free tier + Paid VIP subscription |
| PortSwigger Academy (advanced labs) | Deeper web exploitation labs | Free |
| [**VulnHub**](https://www.vulnhub.com) | Downloadable vulnerable VMs for offline practice | Free |
| [**CTF101.org**](https://ctf101.org) | Reference guide to CTF categories and techniques | Free |
| Personal home labs (e.g., using VirtualBox/Proxmox) | Full control, self-directed practice | Free (uses your own hardware) |

---

## TryHackMe Free Room Directory (2026)

TryHackMe has hundreds of **completely free rooms** (browser-based labs — no local VM setup needed) covering the same skills taught in paid bootcamps. The list below is curated from TryHackMe's official guide, [*Free TryHackMe Training to Learn Cyber Security in 2026*](https://tryhackme.com/resources/blog/free-tryhackme-training-to-learn-cyber-security-in-2026), organized into the 8 topics it covers. Use it alongside the phases above — Networking rooms map to Phase 1, Web rooms to Phase 3/6, Active Directory and Windows rooms to Phase 12 (Offensive/Blue Team specialization), and so on.

**How to use this list:**
- **Total beginner?** Start with *What Is Networking?*, *Intro to Networking*, and *Beginner Path Intro*.
- **Aiming for offensive security?** Follow Networking → Tooling → Web → Active Directory.
- **Aiming for SOC / blue team?** Follow Networking → Windows → Malware → Forensics.
- **Just need one specific skill?** Jump straight to the relevant topic below.

All links open directly on TryHackMe and require only a free account.

### 01. Networking
*Maps to Phase 1 — foundational for every other track.*

[What Is Networking?](https://tryhackme.com/room/whatisnetworking) · [Intro to Networking](https://tryhackme.com/room/introtonetworking) · [Networking Concepts](https://tryhackme.com/room/networkingconcepts) · [Beginner Path Intro](https://tryhackme.com/room/beginnerpathintro) · [Network Traffic Basics](https://tryhackme.com/room/networktrafficbasics) · [DNS in Detail](https://tryhackme.com/room/dnsindetail) · [Layer 2](https://tryhackme.com/room/layer2) · [OpenVPN](https://tryhackme.com/room/openvpn) · [Network Security Essentials](https://tryhackme.com/room/networksecurityessentials) · [Passive Recon](https://tryhackme.com/room/passiverecon) · [Active Recon](https://tryhackme.com/room/activerecon) · [Nmap](https://tryhackme.com/room/nmap02) · [Further Nmap](https://tryhackme.com/room/furthernmap) · [Network Services](https://tryhackme.com/room/networkservices) · [Network Services 2](https://tryhackme.com/room/networkservices2) · [Hydra](https://tryhackme.com/room/hydra) · [Guided Pentest: Infrastructure](https://tryhackme.com/room/guidedpentestinfrastructure) · [Brute It](https://tryhackme.com/room/bruteit) · [Hijack](https://tryhackme.com/room/hijack) · [Bugged](https://tryhackme.com/room/bugged) · [Publisher](https://tryhackme.com/room/publisher) · [Lookup](https://tryhackme.com/room/lookup) · [ChillHack](https://tryhackme.com/room/chillhack) · [Printer Hacking 101](https://tryhackme.com/room/printerhacking101) · [Cowboy Hacker](https://tryhackme.com/room/cowboyhacker) · [Brooklyn Nine Nine](https://tryhackme.com/room/brooklynninenine) · [Agent Sudo](https://tryhackme.com/room/agentsudoctf) · [Lianyu](https://tryhackme.com/room/lianyu)

### 02. Tooling
*Maps to Phase 3/5 — the standard toolkit for pentesters, SOC analysts, and CTF players.*

[Search Skills](https://tryhackme.com/room/searchskills) · [Python Basics](https://tryhackme.com/room/pythonbasics) · [Custom Tooling with Python](https://tryhackme.com/room/customtoolingpython) · [CyberChef: The Basics](https://tryhackme.com/room/cyberchefbasics) · [OhSINT](https://tryhackme.com/room/ohsint) · [Intro to Cyber Threat Intel](https://tryhackme.com/room/cyberthreatintel) · [Burp Suite: Repeater](https://tryhackme.com/room/burpsuiterepeater) · [Metasploit: Introduction](https://tryhackme.com/room/metasploitintro) · [CTF Collection Vol. 1](https://tryhackme.com/room/ctfcollectionvol1) · [Become a Hacker](https://tryhackme.com/room/becomeahackeroa)

### 03. Active Directory
*Maps to Phase 12 — Offensive Security / Red Team specialization.*

[Introduction to Active Directory Authentication](https://tryhackme.com/room/introtoactivedirectoryauthentication) · [AD Basics: Enumeration](https://tryhackme.com/room/adbasicenumeration) · [Introduction to Active Directory Breaching](https://tryhackme.com/room/introductiontoactivedirectorybreaching) · [Attacktive Directory](https://tryhackme.com/room/attacktivedirectory) · [VulnNet: Roasted](https://tryhackme.com/room/vulnnetroasted) · [AD Certificate Templates](https://tryhackme.com/room/adcertificatetemplates) · [Post-Exploitation Basics](https://tryhackme.com/room/postexploit) · [Soupedecode 01](https://tryhackme.com/room/soupedecode01) · [Monitoring Active Directory](https://tryhackme.com/room/monitoringactivedirectory)

### 04. Windows
*Maps to Phase 2 & Phase 12 — Blue Team / SOC specialization.*

[Operating Systems Introduction](https://tryhackme.com/room/operatingsystemsintroduction) · [Windows Command Line](https://tryhackme.com/room/windowscommandline) · [Windows API](https://tryhackme.com/room/windowsapi) · [Vulnerabilities 101](https://tryhackme.com/room/vulnerabilities101) · [Defensive Security Intro](https://tryhackme.com/room/defensivesecurityintroQR) · [Intro to Endpoint Security](https://tryhackme.com/room/introtoendpointsecurity) · [Introduction to EDRs](https://tryhackme.com/room/introductiontoedrs) · [Intro to SIEM](https://tryhackme.com/room/introtosiem) · [Windows Logging for SOC](https://tryhackme.com/room/windowsloggingforsoc) · [Pyramid of Pain](https://tryhackme.com/room/pyramidofpainax) · [Investigating Windows](https://tryhackme.com/room/investigatingwindows) · [Servidae](https://tryhackme.com/room/servidae) · [Ice](https://tryhackme.com/room/ice) · [Blue](https://tryhackme.com/room/blue) · [Blaster](https://tryhackme.com/room/blaster) · [Blueprint](https://tryhackme.com/room/blueprint) · [Atlas](https://tryhackme.com/room/atlas)

### 05. Malware
*Maps to Phase 12 — Malware Analysis specialization.*

[History of Malware](https://tryhackme.com/room/historyofmalware) · [MalMal: Introductory](https://tryhackme.com/room/malmalintroductory) · [Malware Classification](https://tryhackme.com/room/malwareclassification) · [Common Attacks](https://tryhackme.com/room/commonattacks) · [Intro to Antivirus](https://tryhackme.com/room/introtoav) · [Malware Researching](https://tryhackme.com/room/malresearching) · [x86-64 Architecture](https://tryhackme.com/room/x8664arch) · [Phishing Emails 1](https://tryhackme.com/room/phishingemails1tryoe) · [Phishing Emails 2](https://tryhackme.com/room/phishingemails2rytmuv) · [Parrot Post](https://tryhackme.com/room/parrotpost) · [Android Malware Analysis](https://tryhackme.com/room/androidmalwareanalysis)

### 06. Reverse Engineering
*Maps to Phase 12 — Reverse Engineering specialization. Requires C basics (Phase 3) for full comprehension.*

[x86-64 Architecture](https://tryhackme.com/room/x8664arch) · [MalMal: Introductory](https://tryhackme.com/room/malmalintroductory) · [Valley PE](https://tryhackme.com/room/valleype) · [MMA (Malware Analysis)](https://tryhackme.com/room/mma) · [Android Malware Analysis](https://tryhackme.com/room/androidmalwareanalysis) · [0x41haz](https://tryhackme.com/room/0x41haz) · [Dear QA](https://tryhackme.com/room/dearqa)

### 07. Web
*Maps to Phase 3/6 — Web Exploitation and AppSec specialization.*

[Intro to Web Application Security](https://tryhackme.com/room/introwebapplicationsecurity) · [Web Application Basics](https://tryhackme.com/room/webapplicationbasics) · [Web Security Essentials](https://tryhackme.com/room/websecurityessentials) · [HTTP in Detail](https://tryhackme.com/room/httpindetail) · [Vulnerabilities 101](https://tryhackme.com/room/vulnerabilities101) · [NoSQL Injection Tutorial](https://tryhackme.com/room/nosqlinjectiontutorial) · [ffuf](https://tryhackme.com/room/ffuf) · [Breaking Crypto the Simple Way](https://tryhackme.com/room/breakingcryptothesimpleway) · [Detecting Web Attacks](https://tryhackme.com/room/detectingwebattacks) · [Writing Pentest Reports](https://tryhackme.com/room/writingpentestreports) · [Guided Pentest: Web](https://tryhackme.com/room/guidedpentestweb) · [Juicy Details](https://tryhackme.com/room/juicydetails) · [ColddBox: Easy](https://tryhackme.com/room/colddboxeasy) · [Pickle Rick](https://tryhackme.com/room/picklerick) · [Cyborg](https://tryhackme.com/room/cyborgt8) · [Basic Pentesting](https://tryhackme.com/room/basicpentestingjt) · [Tech Supp0rt 1](https://tryhackme.com/room/techsupp0rt1) · [Agent Sudo](https://tryhackme.com/room/agentsudoctf)

### 08. Forensics
*Maps to Phase 12 — Digital Forensics & Incident Response (DFIR) specialization.*

[Intro to Digital Forensics](https://tryhackme.com/room/introdigitalforensics) · [Intro to DFIR](https://tryhackme.com/room/introductoryroomdfirmodule) · [Intro to Logs](https://tryhackme.com/room/introtologs) · [Intro to Endpoint Security](https://tryhackme.com/room/introtoendpointsecurity) · [Intro to Cold System Forensics](https://tryhackme.com/room/introtocoldsystemforensics) · [Forensic Imaging](https://tryhackme.com/room/forensicimaging) · [Memory Analysis Introduction](https://tryhackme.com/room/memoryanalysisintroduction) · [Memory Forensics](https://tryhackme.com/room/memoryforensics) · [Investigating Windows](https://tryhackme.com/room/investigatingwindows) · [Linux Filesystem Analysis](https://tryhackme.com/room/linuxfilesystemanalysis) · [Linux Incident Surface](https://tryhackme.com/room/linuxincidentsurface) · [macOS Forensics Basics](https://tryhackme.com/room/macosforensicsbasics) · [Mobile Acquisition](https://tryhackme.com/room/mobileacquisition) · [Autopsy](https://tryhackme.com/room/autopsy2ze0) · [IR Playbooks](https://tryhackme.com/room/irplaybooks) · [Crack the Hash](https://tryhackme.com/room/crackthehash) · [Parrot Post](https://tryhackme.com/room/parrotpost) · [h4cked](https://tryhackme.com/room/h4cked) · [c4ptur3th3fl4g](https://tryhackme.com/room/c4ptur3th3fl4g) · [Critical](https://tryhackme.com/room/critical) · [Case B4DM755](https://tryhackme.com/room/caseb4dm755)

> 💡 All rooms above are 100% free with a TryHackMe account. Once you've worked through a topic, TryHackMe's paid structured **learning paths** (SOC Analyst, Junior Penetration Tester, Red Teamer, etc.) can take you from beginner to job-ready faster — but they are optional, not required, to make real progress.

---

## Phase 6 — Introduction to CTFs

### What is a CTF?

**Capture The Flag (CTF)** is a cybersecurity competition where participants solve security challenges to find hidden "flags" (proof of a solved challenge).

**Why participate:**
- Problem-solving under realistic constraints
- Research and self-learning skills
- Familiarity with real tools
- Learning under time pressure
- Teamwork
- Exposure to multiple cybersecurity domains at once

> **Important:** CTF skills build strong fundamentals, but CTF challenges and real-world security work are not always the same. CTFs are a training ground, not a full substitute for professional experience.

### CTF Categories

```mermaid
mindmap
  root((CTF Categories))
    Web Exploitation
      SQL Injection
      XSS
      Auth Vulnerabilities
      File Inclusion
      SSRF
    Cryptography
      Classical Ciphers
      Encoding
      RSA Concepts
      Crypto Mistakes
    Reverse Engineering
      Binary Analysis
      Static Analysis
      Debugging
    Binary Exploitation / Pwn
      Buffer Overflow
      Memory Corruption
      Format Strings
    Digital Forensics
      PCAP Analysis
      Metadata
      Disk Images
      Log Analysis
    OSINT
      Public Info Gathering
      Image Investigation
      Geolocation
    Miscellaneous
      Steganography
      Programming
      Hardware
```

**Common tools by category (introduced only once needed, not upfront):**

| Category | Example tools |
|---|---|
| Web | Burp Suite, browser DevTools |
| Reverse Engineering | Ghidra, Cutter, IDA Free |
| Forensics | Wireshark, Autopsy, ExifTool |
| Pwn | GDB, pwntools |
| OSINT | Google Dorking, Shodan, EXIF viewers |

### 📚 Resources — Learning to Solve CTFs

| Resource | Type | Cost |
|---|---|---|
| [CTF101.org](https://ctf101.org) | Reference guide covering every major CTF category | Free |
| [LiveOverflow (YouTube)](https://www.youtube.com/@LiveOverflow) | Excellent binary exploitation & CTF explainer videos | Free |
| [John Hammond (YouTube)](https://www.youtube.com/@_JohnHammond) | CTF walkthroughs across many categories | Free |
| [IppSec (YouTube)](https://www.youtube.com/@ippsec) | In-depth Hack The Box machine walkthroughs | Free |
| [CryptoHack](https://cryptohack.org) | Learn cryptography specifically through CTF-style challenges | Free |
| [GynvaelEN (YouTube)](https://www.youtube.com/@GynvaelEN) | Reverse engineering & CTF streams | Free |
| [pwn.college](https://pwn.college) | Structured binary exploitation / pwn curriculum | Free |

---

## Phase 7 — CTF Learning Progression

```mermaid
flowchart TD
    A[Learn Basics] --> B[Solve Beginner Challenges]
    B --> C[Use Hints When Necessary]
    C --> D[Read Write-ups]
    D --> E[Reproduce the Solution]
    E --> F[Solve Similar Challenges Independently]
    F --> G[Participate in College CTFs]
    G --> H[Join or Form a Team]
    H --> I[Participate in Online CTFs]
    I --> J[Use CTFtime to Find Competitions]
    J --> K[Participate in International CTFs]
    K --> L[Specialize in Preferred Categories]
```

> Do not jump straight into advanced international CTFs. Beginners who try Hack The Box "Insane" machines or top-tier CTFtime events before mastering basics usually get discouraged and quit. Progress through the stages above in order.

---

## Phase 8 — Write-ups & Documentation

### 🟢 How to Read Write-ups (without ruining your own learning)

1. Try solving the challenge independently first.
2. Spend reasonable, honest time researching and experimenting.
3. If stuck, read **only enough** of a write-up to unblock the next step — not the full solution.
4. Stop reading as soon as you're unstuck.
5. Continue solving independently.
6. Reproduce the full solution yourself, from scratch.
7. Take notes on what you learned.

### 🟢 How to Write Your Own Write-ups

Recommended format:

```
Challenge Name
Category
Difficulty
Challenge Description
Initial Analysis
Research and Approach
Tools Used
Step-by-Step Solution
Flag
What Failed
What Worked
Key Learning
Possible Alternative Approach
```

Publish useful write-ups to **GitHub**, a **personal blog**, or **club platforms** where appropriate.

> ⚠️ Do not publish write-ups (even partial ones) for a competition that is still live/ongoing — wait until it officially ends.

### 📚 Good References for Write-ups

| Resource | Why it's useful | Cost |
|---|---|---|
| [CTFtime.org write-up archive](https://ctftime.org/writeups) | Thousands of real write-ups organized by event | Free |
| [0xdf's blog](https://0xdf.gitlab.io) | Extremely detailed, well-structured Hack The Box write-ups — a great style reference | Free |
| [GitHub — awesome-ctf](https://github.com/apsdehal/awesome-ctf) | Curated list of tools, write-ups, and resources | Free |

---

## Phase 9 — Community & Competitions

```mermaid
flowchart TD
    A[Individual Learning] --> B[College Community]
    B --> C[Team Learning]
    C --> D[College CTFs]
    D --> E[Online Beginner CTFs]
    E --> F[CTFtime]
    F --> G[International CTF Competitions]
```

Also invest time in:
- Teamwork and knowledge sharing within the club
- Learning from stronger players — ask how they think, not just what they did
- Attending cybersecurity events, meetups, and conferences (student tickets/CTF villages are often free)
- Reading security blogs and researcher write-ups
- Following current security research and disclosures

**[CTFtime.org](https://ctftime.org)** is the central calendar/ranking site for CTF competitions worldwide — use it to find upcoming events and teams.

### 📚 Community References

| Resource | Type | Cost |
|---|---|---|
| [OWASP Chapters](https://owasp.org/chapters/) | Find or connect with your nearest local OWASP chapter | Free |
| [r/cybersecurity](https://www.reddit.com/r/cybersecurity/) & [r/netsec](https://www.reddit.com/r/netsec/) | Active discussion communities | Free |
| [The Many Hats Club (Discord)](https://discord.com/invite/tmhc) | Large, active infosec Discord community | Free |
| [InfoSec Prep (Discord)](https://discord.gg/infosecprep) | Certification and career discussion community | Free |
| Local conferences (BSides, DEF CON groups, null community — India) | In-person networking, often free/discounted for students | Free–Paid |

---

## Phase 10 — Projects & Portfolio

Certificates alone don't demonstrate skill. Projects do.

```mermaid
flowchart TD
    A[Learning] --> B[Practice] --> C[Projects] --> D[Documentation] --> E[GitHub / Portfolio] --> F[Internships & Opportunities]
```

### 🟢 Beginner Project Ideas
- Simple port scanner
- Password strength checker
- File integrity monitor
- Basic log analyzer
- Simple packet analyzer
- Basic encryption/decryption tool
- Intentionally vulnerable web application (for teaching others)

### 🟡 Intermediate Project Ideas
- SOC home lab
- SIEM lab (e.g., using the free tier of a SIEM tool)
- Honeypot
- Threat intelligence dashboard
- Security automation scripts
- Web security testing tool
- Malware analysis lab (using safe, isolated samples)

Document every project with a clear README explaining the problem, your approach, and what you learned — this is what recruiters and seniors actually read.

### 📚 References for Building & Presenting Projects

| Resource | Why it's useful | Cost |
|---|---|---|
| [Awesome README (GitHub)](https://github.com/matiassingers/awesome-readme) | Examples of well-written project READMEs | Free |
| [GitHub Docs — About READMEs](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes) | Official guidance on documenting a repo | Free |
| [TryHackMe — "DevSecOps" / automation rooms](https://tryhackme.com) | Ideas and guidance for security automation projects | Free tier + Paid |
| [Awesome Security (GitHub)](https://github.com/sbilly/awesome-security) | Large curated list of security tools/projects for inspiration | Free |

---

## Phase 11 — Certifications

> Certifications are **optional tools**, not mandatory milestones. Do not collect them for their own sake.

**What certifications are good for:**
- Structured learning objectives
- Resume visibility / HR screening in some hiring pipelines
- External validation of specific knowledge

**What they are *not*:**
- Proof of practical skill by themselves
- A replacement for projects, CTFs, and hands-on practice
- Something to rush through one after another

**The right order:**

```mermaid
flowchart LR
    A[Learn] --> B[Practice] --> C[Build Skills] --> D[Validate with Certification]
```

**Not this:**

```mermaid
flowchart LR
    A[Watch Course] --> B[Get Certificate] --> C[Watch Another Course] --> D[Get Another Certificate]
```

### Certification Roadmap by Path

> All paths below are **optional** and should be chosen based on your career goals, budget, and job market requirements — not collected all at once.

**🟡 Beginner / General Security**
```
Cybersecurity Fundamentals (free courses)
        ↓
ISC2 Certified in Cybersecurity (CC) — free entry-level cert
        ↓
CompTIA Security+ (or equivalent foundational cert)
        ↓
Choose a specialization
```

**🔵 Offensive Security Path**
```
Foundations → Hands-On Labs → Web + Linux + Networking
        ↓
eJPT (or equivalent beginner practical pentesting cert)
        ↓
More advanced practical pentesting training
        ↓
OSCP (or equivalent) — advanced, aspirational goal
```

**🔵 Defensive / Blue Team Path**
```
Foundations → Linux + Windows + Networking
        ↓
Logs + SIEM + Detection
        ↓
SOC Labs
        ↓
Entry-level security certification (e.g., Security+, BTL1)
        ↓
Specialized Blue Team / IR / Detection Engineering skills
```

**🔵 Cloud Security Path**
```
Networking + Linux
        ↓
Cloud Fundamentals
        ↓
AWS / Azure / GCP fundamentals certification
        ↓
Cloud Security concepts
        ↓
Cloud Security specialization certification
```

> Choose certifications based on the career path you eventually choose — not the other way around.

### 🗺️ The Complete Certification Landscape

For a visual, comprehensive, and frequently updated map of nearly every cybersecurity certification available (organized by domain and difficulty), see:

> **[Paul Jerimy — Security Certification Roadmap](https://pauljerimy.com/security-certification-roadmap/)**

This is one of the most respected community-maintained references for understanding how certifications relate to each other and where a given cert sits in terms of difficulty and specialization. Use it **after** reading the paths above, as a way to explore options within the specialization you're leaning toward — not as a shopping list.

### 📚 Certification Resources (Free & Paid)

| Resource | Type | Cost |
|---|---|---|
| [Paul Jerimy's Security Certification Roadmap](https://pauljerimy.com/security-certification-roadmap/) | Visual map of the entire certification landscape | Free |
| [ISC2 Certified in Cybersecurity (CC)](https://www.isc2.org/certifications/cc) | Official free training and exam voucher (subject to availability) | Free |
| [CompTIA Security+](https://www.comptia.org/certifications/security) | Widely recognized foundational cert | Paid |
| [eJPT (INE)](https://ine.com/learning/certifications/junior-penetration-tester) | Beginner-friendly, practical pentesting certification | Paid (affordable relative to peers) |
| [TCM Security Academy](https://academy.tcm-sec.com) | High-quality, budget-friendly practical courses (PJPT, PNPT etc.) | Paid (low-cost) |
| [Offensive Security (OSCP, OSWE, etc.)](https://www.offsec.com) | Industry-respected advanced practical certifications | Paid (higher cost) |
| [BTL1 — Blue Team Level 1 (Security Blue Team)](https://securityblue.team/btl1) | Practical, affordable blue-team certification | Paid (affordable relative to peers) |
| [AWS Cloud Practitioner / Azure Fundamentals (AZ-900)](https://learn.microsoft.com/en-us/certifications/azure-fundamentals/) | Entry-level cloud certifications, official free learning paths | Free learning material / Paid exam |
| [Cybrary](https://www.cybrary.it) | Certification prep courses across domains | Free tier + Paid tier |

---

## Phase 12 — Specialization

Only specialize after building common foundations and sampling multiple domains through Phases 4–9.

```mermaid
flowchart TD
    CS[CYBERSECURITY] --> OFF[Offensive Security / Red Team]
    CS --> APP[Web / Application Security]
    CS --> BLUE[Blue Team / SOC]
    CS --> DFIR[Digital Forensics & Incident Response]
    CS --> RE[Reverse Engineering]
    CS --> MAL[Malware Analysis]
    CS --> CLOUD[Cloud Security]
    CS --> NET[Network Security]
    CS --> TI[Threat Intelligence]
    CS --> IOT[IoT / Embedded Security]
    CS --> GRC[GRC]
```

| Specialization | Main skills | Common tools | Beginner project idea |
|---|---|---|---|
| Offensive / Red Team | Enumeration, exploitation, reporting | Nmap, Burp Suite, Metasploit | Report a full pentest of a deliberately vulnerable VM |
| Web / AppSec | HTTP deep-dive, OWASP Top 10 | Burp Suite, OWASP ZAP | Find & document bugs in an intentionally vulnerable web app |
| Blue Team / SOC | Log analysis, detection, alert triage | SIEM tools, Wireshark | Build a mini SOC home lab and detect simulated attacks |
| DFIR | Evidence handling, timeline analysis | Autopsy, Wireshark, Volatility | Analyze a sample disk/memory image and write a forensic report |
| Reverse Engineering | Assembly basics, static/dynamic analysis | Ghidra, x64dbg | Reverse a simple beginner "crackme" binary |
| Malware Analysis | Safe sandboxing, behavior analysis | Cuckoo Sandbox, PEStudio | Analyze a known safe malware sample in an isolated VM |
| Cloud Security | IAM, cloud architecture, misconfig detection | AWS/Azure free tier, ScoutSuite | Find intentional misconfigurations in a cloud CTF range |
| Network Security | Traffic analysis, firewall/IDS config | Wireshark, Snort | Set up and tune an IDS in a home lab |
| Threat Intelligence | OSINT, IOC analysis | MISP, VirusTotal | Track and document a public threat actor's known TTPs |
| IoT / Embedded | Firmware analysis, hardware interfaces | Binwalk, UART tools | Analyze the firmware of an open-source IoT project |
| GRC | Frameworks, risk assessment, compliance | NIST/ISO frameworks | Write a mock risk assessment for a sample organization |

> Keep the tool list per specialization small at first — depth in a few tools beats shallow exposure to many.

### 📚 Resources by Specialization

| Specialization | Free resource | Paid resource |
|---|---|---|
| Offensive / Red Team | [TryHackMe "Offensive Pentesting" path](https://tryhackme.com) | [Hack The Box Academy](https://academy.hackthebox.com) |
| Web / AppSec | [PortSwigger Web Security Academy](https://portswigger.net/web-security) | [PentesterLab Pro](https://pentesterlab.com) |
| Blue Team / SOC | [LetsDefend](https://letsdefend.io) (free tier) | [LetsDefend Pro](https://letsdefend.io) / [Security Blue Team](https://securityblue.team) |
| DFIR | [SANS DFIR free webcasts & posters](https://www.sans.org/webcasts/) | [SANS FOR-series courses](https://www.sans.org/cyber-security-courses/) |
| Reverse Engineering | [Malware Unicorn RE101/RE102 (free workshops)](https://malwareunicorn.org/#/workshops) | [OpenSecurityTraining2](https://p.ost2.fyi) (free too, listed for completeness) |
| Malware Analysis | [Any.Run](https://any.run) (free sandbox tier) | [Practical Malware Analysis & Triage (TCM Security)](https://academy.tcm-sec.com) |
| Cloud Security | [AWS Skill Builder](https://skillbuilder.aws) / [Microsoft Learn](https://learn.microsoft.com) | [A Cloud Guru / Pluralsight](https://www.pluralsight.com) |
| Network Security | [Wireshark University free tutorials](https://www.wireshark.org/docs/) | [Cisco NetAcad advanced courses](https://www.netacad.com) |
| Threat Intelligence | [MISP Project documentation](https://www.misp-project.org) | [SANS FOR578](https://www.sans.org/cyber-security-courses/cyber-threat-intelligence/) |
| IoT / Embedded | [OWASP IoT Top 10](https://owasp.org/www-project-internet-of-things/) | Specialized hardware hacking courses (e.g., at DEF CON villages) |
| GRC | [NIST Cybersecurity Framework (free)](https://www.nist.gov/cyberframework) | [ISACA CGRC / CRISC training](https://www.isaca.org) |

---

## Phase 13 — Career Development

```mermaid
flowchart TD
    A[Foundations] --> B[Practice] --> C[CTFs / Labs] --> D[Projects]
    D --> E[Documentation] --> F[Specialization] --> G[Certification if Useful]
    G --> H[Portfolio] --> I[Internships / Career]
```

Build up in parallel:
- A clean, active **GitHub** with real projects (not empty tutorial forks)
- Technical **write-ups** demonstrating how you think, not just final answers
- Consistent **CTF participation** (even modest placements show growth)
- A professional **LinkedIn** presence
- Real **networking** with the security community (clubs, conferences, Discords)
- **Open-source contributions**, even small ones
- **Internships** as early as feasible
- Independent **research** or blog posts on topics you find interesting
- 🔵 **Bug bounty** — only once you have solid AppSec fundamentals; treat it as a specialization, not a shortcut
- **Continuous learning** — the field changes constantly; this roadmap doesn't end at graduation

### 📚 Career Resources

| Resource | Why it's useful | Cost |
|---|---|---|
| [Paul Jerimy — Security Certification Roadmap](https://pauljerimy.com/security-certification-roadmap/) | Plan which certifications matter for your target role | Free |
| [HackerOne — Hacktivity](https://hackerone.com/hacktivity) | Read real, disclosed bug bounty reports | Free |
| [Bugcrowd University](https://www.bugcrowd.com/hackers/bugcrowd-university/) | Free bug bounty training material | Free |
| [LinkedIn Learning](https://www.linkedin.com/learning/) | Resume, interview, and professional-skills courses | Paid (often free via university library access) |
| [OWASP Chapters](https://owasp.org/chapters/) | Local networking, mentorship, and CTF opportunities | Free |
| [levels.fyi](https://www.levels.fyi) | Reference for role levels and compensation research | Free |

---

## Learning Philosophy

```mermaid
flowchart TD
    A[Learn Concept] --> B[Practice It] --> C[Experiment Safely]
    C --> D[Fail and Debug] --> E[Understand Why It Works]
    E --> F[Document What You Learned] --> G[Move Forward]
```

### Avoid Certificate Collecting

Do not build your learning around "Watch Course → Get Certificate → Repeat." That produces credentials without competence.

**Priority order:**

> **Understanding > Practical Skill > Problem Solving > Documentation > Certification**

---

## Master Visual Roadmap

```mermaid
flowchart TD
    START([START]) --> Q[What is Cybersecurity?]
    Q --> DOM[Explore Domains]
    DOM --> FOUND[Build Foundations]

    subgraph FOUNDATIONS [" "]
        direction LR
        F1[Computer Fundamentals]
        F2[Networking]
        F3[Linux]
        F4[Windows]
        F5[Web Fundamentals]
        F6[Basic Programming]
    end

    FOUND --> FOUNDATIONS
    FOUNDATIONS --> SEC[Security Fundamentals]
    SEC --> HANDS[Hands-On Practice]

    subgraph PRACTICE [" "]
        direction LR
        P1[Guided Labs]
        P2[Security Platforms]
        P3[Home Labs]
    end

    HANDS --> PRACTICE
    PRACTICE --> CTFF[CTF Fundamentals]
    CTFF --> BCTF[Beginner CTFs]
    BCTF --> DOC[Write-ups + Documentation]
    DOC --> COMP[College + Online CTFs]
    COMP --> INTL[CTFtime + International Competitions]
    INTL --> EXPLORE[Explore Specializations]
    EXPLORE --> CHOOSE[Choose a Path]

    subgraph PATHS [" "]
        direction LR
        S1[Offensive Security]
        S2[Blue Team]
        S3[DFIR]
        S4[AppSec]
        S5[Cloud Security]
        S6[Reverse Engineering]
        S7[Other Fields]
    end

    CHOOSE --> PATHS
    PATHS --> PROJ[Projects + Portfolio]
    PROJ --> CERT[Relevant Certifications]
    CERT --> CAREER([Internships / Research / Career])
```

---

## Consolidated Resource Library

A single quick-reference list pulling together the most important links from every phase above. Use the phase sections for context on *when* to use each one.

### 🌐 Foundational Learning (Free)
- [OWASP.org](https://owasp.org) — Top 10 lists, projects, local chapters
- [CS50 (Harvard)](https://cs50.harvard.edu/x/) — computer science foundations
- [Professor Messer](https://www.professormesser.com) — Network+ and Security+ video courses
- [TryHackMe](https://tryhackme.com) — guided cybersecurity paths (free + paid tiers); see the [full free room directory](#tryhackme-free-room-directory-2026) above
- [OverTheWire](https://overthewire.org/wargames/) — Linux and problem-solving wargames
- [PortSwigger Web Security Academy](https://portswigger.net/web-security) — the standard for learning web security
- [MDN Web Docs](https://developer.mozilla.org) — web technology reference
- [Cybrary](https://www.cybrary.it) — broad course library (free + paid)

### 🎯 CTFs & Practice (Free unless noted)
- [picoCTF](https://picoctf.org) · [Root-Me](https://www.root-me.org) · [Hacker101](https://www.hacker101.com) · [CTF101.org](https://ctf101.org)
- [Hack The Box](https://www.hackthebox.com) *(free + paid)* · [VulnHub](https://www.vulnhub.com)
- [CTFtime.org](https://ctftime.org) — competition calendar and rankings
- [CryptoHack](https://cryptohack.org) · [pwn.college](https://pwn.college)

### 📺 YouTube Channels
- [LiveOverflow](https://www.youtube.com/@LiveOverflow) — binary exploitation, CTFs
- [IppSec](https://www.youtube.com/@ippsec) — Hack The Box walkthroughs
- [John Hammond](https://www.youtube.com/@_JohnHammond) — CTFs and malware analysis
- [NetworkChuck](https://www.youtube.com/@NetworkChuck) — beginner-friendly IT/security explainers
- [GynvaelEN](https://www.youtube.com/@GynvaelEN) — reverse engineering streams

### 🎓 Certifications
- [**Paul Jerimy's Security Certification Roadmap**](https://pauljerimy.com/security-certification-roadmap/) — the master map of the certification landscape
- [ISC2 CC](https://www.isc2.org/certifications/cc) *(free)* · [CompTIA Security+](https://www.comptia.org/certifications/security) *(paid)*
- [TCM Security Academy](https://academy.tcm-sec.com) *(paid, budget-friendly)* · [Offensive Security](https://www.offsec.com) *(paid, advanced)*
- [INE / eJPT](https://ine.com) *(paid)* · [Security Blue Team / BTL1](https://securityblue.team) *(paid)*

### 📰 Stay Current
- [The Hacker News](https://thehackernews.com) · [Krebs on Security](https://krebsonsecurity.com)
- [r/netsec](https://www.reddit.com/r/netsec/) · [r/cybersecurity](https://www.reddit.com/r/cybersecurity/)
- [HackerOne Hacktivity](https://hackerone.com/hacktivity) — real disclosed vulnerability reports

> 💡 **Tip for the club:** keep this list updated as a living document — platforms and free-tier offers change over time. When in doubt, prefer official documentation and well-known community resources over random blog posts.

---

## Design Notes for This Roadmap

- 🟢 = mandatory foundation, 🟡 = recommended, 🔵 = optional/later, 🔴 = advanced/not for beginners
- No paid platform is required to progress through this roadmap — TryHackMe, OverTheWire, PortSwigger Academy, and picoCTF all have generous free tiers or are fully free
- Advanced topics (exploit development, malware development, advanced Active Directory attacks) are intentionally placed in later specialization phases, not the beginner track
- This document is meant to be **living** — update it as tools, platforms, and certifications evolve

---

*Maintained by the OWASP Student Chapter for anyone starting their cybersecurity journey. Contributions and corrections welcome via pull request.*
