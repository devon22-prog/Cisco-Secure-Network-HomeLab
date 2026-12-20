# Unit 03 - Firewall Configuration

## Objective
Securing the established network connectivity
---

## Tools and Equipment
 

## Network Configuration

### Internal Network
- Network Address: 192.168.10.0/24
- Subnet Mask: 255.255.255.0
- Default Gateway: 192.168.10.1

### External Network
- Network Address: 203.0.113.0/24
- Subnet Mask: 255.255.255.0
- Default Gateway: 203.0.113.1

### Device Addressing

| Device | IPv4 Address | Default Gateway |
|---|---|---|
| PC-01 | 192.168.10.10 | 192.168.10.1 |
| PC-02 | 192.168.10.11 | 192.168.10.1 |
| PC-03 | 192.168.10.12 | 192.168.10.1 |
| PC-04 | 192.168.10.13 | 192.168.10.1 |
| Router G0/0 | 10.0.0.1 | N/A |
| Router G0/1 | 203.0.113.1 | N/A |
| Router G0/2 | 203.0.113.1 | N/A |

| EXT-SERVER-01 | 203.0.113.10 | 203.0.113.1 |

All devices were configured using static IPv4 addressing.

The external network represents a simulated internet environment rather than a connection to the public internet.

---

## Evidence 1 - Router Config

---
## Technical explenation


## Skills Developed

---

## Conclusion
Successfully configurted a router and server to demonstrate communication between a local LAN connected host and an external server on a completely different subnet.
