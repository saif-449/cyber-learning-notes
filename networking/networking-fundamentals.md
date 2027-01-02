# Networking Fundamentals — My Notes

## What is a Network?
A network connects devices so they can share data and resources.
Types: LAN (small area, like home/office), WAN (large area, like the internet), MAN (city level).

## IP Address
- Every device on a network gets an IP address — its identity.
- IPv4 example: `192.168.1.10` (32-bit, 4 parts)
- IPv6 example: `2001:db8::1` (128-bit, much larger)
- Private IP: used inside LAN (192.168.x.x, 10.x.x.x, 172.16–31.x.x)
- Public IP: visible on the internet, given by ISP.

## MAC Address
- Physical address of the network card, burned in hardware.
- Example: `00:1A:2B:3C:4D:5E`
- Works at Layer 2, IP works at Layer 3.

## DNS (Domain Name System)
- Converts domain names to IP addresses. `google.com` → IP
- Like a phonebook of the internet: people remember names, computers connect to numbers.
- DNS normally uses port 53 (UDP, and TCP for large replies).

Common record types:

| Record | Points to | Example use |
|---|---|---|
| A | An IPv4 address | `example.com` → `93.184.216.34` |
| AAAA | An IPv6 address | `example.com` → an IPv6 address |
| CNAME | Another domain name (alias) | `www.example.com` → `example.com` |
| MX | A mail server | Where email for the domain should go |
| TXT | Plain text | Often used to prove domain ownership or publish mail rules |
| NS | A name server | Which servers answer DNS questions for the domain |

- **TTL (Time To Live):** how long a DNS answer may be cached before asking again. A short TTL means changes spread faster; a long TTL means fewer lookups.
- A CNAME points to a *name*, not directly to an IP — that name is then looked up again.
- Quick check from a terminal: `nslookup example.com` shows the address DNS returns.

Why this matters for security learning: DNS answers decide where traffic actually goes, so wrong or stale records can send users to the wrong server. Checking records is a basic first step when understanding a domain.

## TCP vs UDP
| TCP | UDP |
|---|---|
| Connection-based | Connectionless |
| Reliable, confirms delivery | Fast, no confirmation |
| Web, email, file transfer | Video streaming, gaming, DNS |

## Ports
- An IP address identifies the device; a port identifies which service on that device should receive the data.
- Think of it like a building (IP) and a room number (port).
- Total ports: 0–65535. Ports 0–1023 are the well-known ports for common services.

Common ports I should recognise:

| Port | Service | TCP/UDP | What it does |
|---|---|---|---|
| 21 | FTP | TCP | File transfer (old, not encrypted) |
| 22 | SSH | TCP | Secure remote login to a Linux/server machine |
| 25 | SMTP | TCP | Sending email |
| 53 | DNS | UDP (TCP for large replies) | Domain name → IP lookup |
| 80 | HTTP | TCP | Websites without encryption |
| 443 | HTTPS | TCP | Websites with encryption (TLS) |
| 3306 | MySQL | TCP | MySQL database |
| 3389 | RDP | TCP | Windows remote desktop |

Why this matters for security learning: every open port means a service is listening, and every listening service is something that must be kept updated and configured safely. An open port by itself is not a problem — an old, unpatched, or wrongly exposed service behind it can be.

## OSI Model (7 Layers)
1. Physical — cables, signals
2. Data Link — MAC, switches
3. Network — IP, routers
4. Transport — TCP/UDP, ports
5. Session — connection management
6. Presentation — encryption, formatting
7. Application — HTTP, DNS, FTP

Memory trick: **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way

## TCP/IP Model (4 Layers)
Network Access → Internet → Transport → Application

## Subnetting Basics
- Subnet mask divides network part and host part of an IP.
- `192.168.1.10/24` means first 24 bits = network, last 8 = host.
- /24 network has 256 addresses, 254 usable for devices.

## Key Devices
- **Switch** — connects devices in a LAN (Layer 2)
- **Router** — connects different networks, routes by IP (Layer 3)
- **Modem** — connects home network to ISP
- **Firewall** — filters traffic by rules

## Important Commands
```bash
ping google.com        # check connectivity
ipconfig / ifconfig    # see IP configuration
nslookup google.com    # DNS lookup
tracert / traceroute   # path packets take
netstat -an            # open ports and connections
```

---
*Notes from my Networking Fundamentals learning. Linux basics and Python basics are done too — see the linux and python folders.*
