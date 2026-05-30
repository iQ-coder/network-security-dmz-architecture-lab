
# Network Security DMZ Architecture Lab

A flagship Cisco Packet Tracer lab implementing a full enterprise-grade network security architecture featuring a multi-zone DMZ, VLAN-segmented internal LAN, layered ACL enforcement, and static routing across a realistic three-tier topology.

This project ties together concepts from all previous labs — VLANs, inter-VLAN routing, static routing, and ACL-based security — into a single cohesive, portfolio-ready design.

---

## Objectives

- Design and implement a multi-zone security architecture (Outside, DMZ, Inside)
- Segment the internal LAN into department VLANs with granular access control
- Enforce perimeter security using extended ACLs on edge and internal routers
- Isolate sensitive internal resources (DB Server) from untrusted zones
- Apply defense-in-depth by layering ACLs at multiple points in the network

---

## Topology

```
Internet (PC-OUTSIDE)
        |
      R-ISP
        | Se0/3/0 — Se0/3/0
      R-EDGE
        | Gig0/1              Gig0/2
      DMZ-SW               R-INSIDE
     /      \                  | Gig0/1
 WEB-Server  WEB-DB           MLS
 172.16.1.20 172.16.1.10    /  |  \
                         Fa0/2 Fa0/3 Fa0/4
                           |     |      |
                         SW-IT SW-STAFF INTERNAL-DB
                           |    /    \   192.168.40.10
                         PC-IT PC-HR  PC-SALES
```

### Security Zones

| Zone | Description |
|------|-------------|
| Outside | Internet-facing — simulated by R-ISP and PC-OUTSIDE |
| DMZ | Public-facing servers — WEB-Server and WEB-DB |
| Inside | VLAN-segmented internal LAN — IT, HR, Sales departments |
| DB | Isolated internal database — INTERNAL-DB on VLAN 40 |

---

## Device Table

| Device | Model | Role |
|--------|-------|------|
| R-ISP | Cisco 2911 | Simulates ISP / internet |
| R-EDGE | Cisco 2911 | Perimeter router, first line of defense |
| R-INSIDE | Cisco 2911 | Internal router, second line of defense |
| MLS | Cisco 3560-24PS | Multilayer switch, inter-VLAN routing |
| SW-IT | Cisco 2960-24TT | Access switch for IT department |
| SW-STAFF | Cisco 2960-24TT | Access switch for HR and Sales |
| WEB-Server | Server-PT | Public web server in DMZ |
| WEB-DB | Server-PT | Web application database in DMZ |
| INTERNAL-DB | Server-PT | Internal company database, VLAN 40 |
| PC-IT | PC-PT | IT department workstation |
| PC-HR | PC-PT | HR department workstation |
| PC-SALES | PC-PT | Sales department workstation |
| PC-OUTSIDE | PC-PT | Simulates external internet user |

---

## Addressing Table

| Device | Interface | IP Address | Subnet Mask | Gateway |
|--------|-----------|------------|-------------|---------|
| R-ISP | Se0/3/0 | 203.0.113.1 | 255.255.255.252 | — |
| R-ISP | Gig0/0 | 8.8.8.1 | 255.255.255.0 | — |
| R-EDGE | Se0/3/0 | 203.0.113.2 | 255.255.255.252 | — |
| R-EDGE | Gig0/1 | 172.16.1.1 | 255.255.255.0 | — |
| R-EDGE | Gig0/2 | 10.0.0.1 | 255.255.255.252 | — |
| R-INSIDE | Gig0/0 | 10.0.0.2 | 255.255.255.252 | — |
| R-INSIDE | Gig0/1 | 192.168.1.1 | 255.255.255.252 | — |
| MLS | Fa0/1 | 192.168.1.2 | 255.255.255.252 | — |
| MLS | Vlan10 SVI | 192.168.10.1 | 255.255.255.0 | — |
| MLS | Vlan20 SVI | 192.168.20.1 | 255.255.255.0 | — |
| MLS | Vlan30 SVI | 192.168.30.1 | 255.255.255.0 | — |
| MLS | Vlan40 SVI | 192.168.40.1 | 255.255.255.0 | — |
| MLS | Vlan50 SVI | 192.168.50.1 | 255.255.255.0 | — |
| WEB-Server | Fa0 | 172.16.1.20 | 255.255.255.0 | 172.16.1.1 |
| WEB-DB | Fa0 | 172.16.1.10 | 255.255.255.0 | 172.16.1.1 |
| INTERNAL-DB | Fa0 | 192.168.40.10 | 255.255.255.0 | 192.168.40.1 |
| PC-IT | Fa0 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC-HR | Fa0 | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| PC-SALES | Fa0 | 192.168.30.10 | 255.255.255.0 | 192.168.30.1 |
| PC-OUTSIDE | Fa0 | 8.8.8.10 | 255.255.255.0 | 8.8.8.1 |

---

## VLAN Table

| VLAN ID | Name | Subnet | Purpose |
|---------|------|--------|---------|
| 10 | IT | 192.168.10.0/24 | IT department workstations |
| 20 | HR | 192.168.20.0/24 | HR department workstations |
| 30 | SALES | 192.168.30.0/24 | Sales department workstations |
| 40 | DB | 192.168.40.0/24 | Internal database server |
| 50 | MGMT | 192.168.50.0/24 | Network management |

---

## Routing Table (Static Routes)

| Device | Destination | Mask | Next Hop | Purpose |
|--------|-------------|------|----------|---------|
| MLS | 0.0.0.0 | 0.0.0.0 | 192.168.1.1 | Default route to R-INSIDE |
| R-INSIDE | 192.168.0.0 | 255.255.0.0 | 192.168.1.2 | All internal subnets via MLS |
| R-INSIDE | 0.0.0.0 | 0.0.0.0 | 10.0.0.1 | Default route to R-EDGE |
| R-EDGE | 192.168.0.0 | 255.255.0.0 | 10.0.0.2 | Internal subnets via R-INSIDE |
| R-EDGE | 0.0.0.0 | 0.0.0.0 | 203.0.113.1 | Default route to ISP |
| R-ISP | 0.0.0.0 | 0.0.0.0 | 203.0.113.2 | Default route to R-EDGE |

---

## ACL Documentation

### OUTSIDE_IN — Applied inbound on R-EDGE Se0/3/0

Controls what the internet is allowed to send into the network.

| Rule | Protocol | Source | Destination | Port | Action |
|------|----------|--------|-------------|------|--------|
| 1 | TCP | any | 172.16.1.20 | 80 | Permit |
| 2 | TCP | any | 172.16.1.20 | 443 | Permit |
| 3 | IP | any | any | any | Deny |

> Only HTTP and HTTPS traffic destined for the WEB-Server is permitted. All other inbound traffic from the internet is dropped.

---

### DMZ_BLOCK — Applied inbound on R-INSIDE Gig0/0

Prevents the DMZ from initiating connections into the internal LAN.

| Rule | Protocol | Source | Destination | Flag | Action |
|------|----------|--------|-------------|------|--------|
| 1 | TCP | 172.16.1.0/24 | 192.168.0.0/16 | established | Permit |
| 2 | ICMP | 172.16.1.0/24 | 192.168.0.0/16 | echo-reply | Permit |
| 3 | IP | 172.16.1.0/24 | 192.168.0.0/16 | — | Deny |
| 4 | IP | any | any | — | Permit |

> Return traffic from DMZ to LAN (TCP established sessions and ICMP echo-replies) is permitted. New connections initiated from the DMZ into the LAN are blocked.

---

### IT_RULES — Applied inbound on MLS VLAN 10 SVI

| Rule | Protocol | Source | Destination | Port | Action |
|------|----------|--------|-------------|------|--------|
| 1 | TCP | 192.168.10.0/24 | 172.16.1.20 | 80 | Permit |
| 2 | TCP | 192.168.10.0/24 | 172.16.1.20 | 443 | Permit |
| 3 | TCP | 192.168.10.0/24 | 172.16.1.20 | 22 | Permit |
| 4 | TCP | 192.168.10.0/24 | 192.168.40.10 | 22 | Permit |
| 5 | TCP | 192.168.10.0/24 | 192.168.40.10 | 1433 | Permit |
| 6 | IP | any | any | — | Deny |

---

### HR_RULES — Applied inbound on MLS VLAN 20 SVI

| Rule | Protocol | Source | Destination | Port | Action |
|------|----------|--------|-------------|------|--------|
| 1 | TCP | 192.168.20.0/24 | 172.16.1.20 | 80 | Permit |
| 2 | TCP | 192.168.20.0/24 | 172.16.1.20 | 443 | Permit |
| 3 | TCP | 192.168.20.0/24 | 192.168.40.10 | 1433 | Permit |
| 4 | IP | any | any | — | Deny |

---

### SALES_RULES — Applied inbound on MLS VLAN 30 SVI

| Rule | Protocol | Source | Destination | Port | Action |
|------|----------|--------|-------------|------|--------|
| 1 | TCP | 192.168.30.0/24 | 172.16.1.20 | 80 | Permit |
| 2 | TCP | 192.168.30.0/24 | 172.16.1.20 | 443 | Permit |
| 3 | TCP | 192.168.30.0/24 | 192.168.40.10 | 1433 | Permit |
| 4 | IP | any | any | — | Deny |

---

## Access Control Matrix

| Source | WEB-Server (HTTP) | WEB-Server (HTTPS) | WEB-Server (SSH) | INTERNAL-DB (1433) | INTERNAL-DB (SSH) |
|--------|-------------------|--------------------|--------------------|---------------------|-------------------|
| Internet | ✓ | ✓ | ✗ | ✗ | ✗ |
| IT | ✓ | ✓ | ✓ | ✓ | ✓ |
| HR | ✓ | ✓ | ✗ | ✓ | ✗ |
| Sales | ✓ | ✓ | ✗ | ✓ | ✗ |
| DMZ | ✗ | ✗ | ✗ | ✗ | ✗ |

---

## Test Results

| Test | From | To | Expected | Result |
|------|------|----|----------|--------|
| HTTP access | PC-OUTSIDE | WEB-Server | ✓ Allowed | ✓ Pass |
| ICMP from internet | PC-OUTSIDE | WEB-Server | ✗ Blocked | ✓ Pass |
| DMZ → LAN ping | WEB-Server | PC-IT | ✗ Blocked | ✓ Pass |
| LAN → DMZ HTTP | PC-IT | WEB-Server | ✓ Allowed | ✓ Pass |
| IT SSH to WEB-Server | PC-IT | WEB-Server | ✓ Allowed | ✓ Pass |
| HR SSH to WEB-Server | PC-HR | WEB-Server | ✗ Blocked | ✓ Pass |
| IT access to INTERNAL-DB | PC-IT | INTERNAL-DB | ✓ Allowed | ✓ Pass |
| HR access to INTERNAL-DB | PC-HR | INTERNAL-DB | ✓ Allowed | ✓ Pass |
| Internet → INTERNAL-DB | PC-OUTSIDE | INTERNAL-DB | ✗ Blocked | ✓ Pass |

---

## Key Concepts Demonstrated

- **Defense in depth** — two routers at the perimeter, each with its own ACL layer
- **DMZ architecture** — public-facing services isolated between two firewalls
- **Database separation** — public WEB-DB in DMZ, sensitive INTERNAL-DB inside LAN
- **VLAN segmentation** — department isolation at Layer 2 and Layer 3
- **Extended ACLs** — port-level and protocol-level filtering
- **ICMP handling** — explicit echo-reply permits required (established keyword is TCP-only)
- **Principle of least privilege** — each department only has access to what it needs
- **SSH hardening** — RSA 1024-bit keys, SSHv2 enforced on all devices, 
  Telnet disabled via `transport input ssh`, local authentication via 
  `login local`
---

## Tools Used

- Cisco Packet Tracer 8.x
- Cisco 2911 Routers
- Cisco 3560-24PS Multilayer Switch
- Cisco 2960-24TT Layer 2 Switches
- ## Management Plane Security
All network devices are hardened for remote management:
- SSHv2 only — Telnet disabled on all VTY lines
- Local authentication with encrypted credentials
- RSA 1024-bit keys generated on all devices
- `service password-encryption` enabled globally
