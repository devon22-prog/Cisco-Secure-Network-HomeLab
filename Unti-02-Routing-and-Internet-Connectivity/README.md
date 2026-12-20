# Unit 02 - Routing and Internet Connectivity 

## Objective
Establish a communication between two seperate IP networks using a Cisco router
---

## Tools and Equipment
- Cisco Server PT 
- Cisco Router 1911
- Straight Through Copper Wire
- Copper Cross Over Wire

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
| Router G0/0 | 192.168.10.1 | N/A |
| Router G0/1 | 203.0.113.1 | N/A |
| EXT-SERVER-01 | 203.0.113.10 | 203.0.113.1 |

All devices were configured using static IPv4 addressing.

The external network represents a simulated internet environment rather than a connection to the public internet.

---

## Evidence 1 - Router Config
![RouterConfig](ROUTERCONFIG.png)

Configured two GigabitEthernet interfaces using Cisco IOS commands to establish connections to the internal and external networks.

Verified that both configured router interfaces were operational and assigned the appropriate IPv4 addresses.

The router interfaces serve as the default gateways for their respective networks.
---

## Evidence 2 - Rachability
![Reachability](screenshots/REACH.png)
![Reachbackability](screenshots/REACHBACK.png)

Performed ICMP connectivity tests to validate communication between separate IP networks.

Testing demonstrated that PC-01 could communicate with the router's external interface and the external server. Reverse connectivity testing also demonstrated that the external server could initiate communication with PC-01.

These results established bidirectional connectivity between the internal and external networks.
---

## Evidence 3 - Packet Generation 
![Generate](screenshots/GEN.png)

Utilized Cisco Packet Tracer's Simulation mode to generate an ICMP packet from PC-01 to the external server.

This exercise provided a visual representation of packet forwarding through the internal switch and router toward a destination on a separate subnet.
---
## Technical explenation
When an internal endpoint generates a packet destined for an external network, it determines that the destination IP address is outside its local subnet and forwards the packet toward its default gateway.

Upon receiving the packet, the router examines the destination IP address and consults its routing table to determine the appropriate outgoing interface.

Because both networks are directly connected to the router, manually configured static routes are not required.

During normal routing, the source and destination IP addresses remain unchanged, while the Ethernet source and destination MAC addresses are updated for the outgoing network segment.

The router also decrements the packet's Time to Live (TTL) value to prevent packets from circulating indefinitely.

## Skills Developed
Cisco IOS command-line configuration

Router interface configuration

Default gateway configuration

Static IPv4 addressing

External server configuration

Inter-network connectivity validation

Routing table analysis

ICMP packet generation

Packet forwarding and simulation

Network security risk identification

---

## Conclusion
Successfully configurted a router and server to demonstrate communication between a local LAN connected host and an external server on a completely different subnet.
