# Unit 01 - Basic LAN Configuration

## Objective
Build a basic LAN network using using a switch and four connected endpoints capable
of communicating with one another.

---

## Tools and Equipment
- Cisco Packet Tracer
- Cisco 2960 Switch
- Four PC-PT endpoints
- Copper straight-through Ethernet cables

## Network Configuration

| Device | IPv4 Address | Switch Port |
|---|---|---|
| PC-01 | 192.168.10.10 | Fa0/1 |
| PC-02 | 192.168.10.11 | Fa0/2 |
| PC-03 | 192.168.10.12 | Fa0/3 |
| PC-04 | 192.168.10.13 | Fa0/4 |
- Network: 192.168.10.0/24
- Subnet Mask: 255.255.255.0
- VLAN: 1
- Address Assignment: Static
- Switch: SW-LAN-01

---

## Evidence 1 - LAN Connectivity Validation

![LAN Connectivity](screenshots/lan-connectivity-test.png)

---
## Evidence 2 - ARP Table Analysis

![ARP Table](screenshots/pc01-arp-table.png)

---
## Evidence 3 - Switch Interface and MAC Address Analysis

![MAC Address Table](screenshots/switch-mac-address-table.png)

---
## Technical explenation
The switch dynamically learns the source MAC addresses of all connected enpoints and associates them with their respective switch ports. <br>
Endpoints use ARP to resolve IPv4 addresses to MAC addresses. <br>
The switch uses its MAC address table to forward ethernet frames toward theeir intended destinations. <br>

## Skills Developed
- Basic LAN design and implementation
- Static IPv4 address configuration
- Subnet identification
- Ethernet switching fundamentals
- ARP table analysis
- MAC address table analysis
- Cisco IOS command-line navigation
- ICMP connectivity testing
- Network connectivity troubleshooting

---

## Conclusion

Successfully configured a four-endpoint LAN and
validated connectivity from PC-01 to the other
three endpoints.

Investigated and resolved an IPv4 addressing
misconfiguration while developing practical
knowledge of Layer 2 switching and Layer 3
addressing.

