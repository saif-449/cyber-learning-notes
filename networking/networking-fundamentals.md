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
- Like a phonebook of the internet.
- Common record types: A (IPv4), AAAA (IPv6), CNAME (alias), MX (mail).

## TCP vs UDP
| TCP | UDP |
|---|---|
| Connection-based | Connectionless |
| Reliable, confirms delivery | Fast, no confirmation |
| Web, email, file transfer | Video streaming, gaming, DNS |

## Ports
- Ports identify which service on a device should receive data.
- Well-known ports: 80 HTTP, 443 HTTPS, 22 SSH, 21 FTP, 25 SMTP, 53 DNS, 3306 MySQL.
- Total ports: 0–65535.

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
*Notes from my Networking Fundamentals learning. Next: Linux basics, then Python.*
