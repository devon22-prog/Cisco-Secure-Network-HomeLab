# Unit 03 - Firewall Configuration

## Objective

Secure the established network connectivity by implementing a Cisco ASA firewall, configuring security zones, establishing static routes, and restricting unauthorized external traffic while maintaining authorized internal and external communication.
---

## Tools and Equipment
 - Cisco Packet Tracer
- Cisco ASA 5506-X Firewall
- Cisco 2911 Router
- Cisco 2960 Switch
- Four Internal Workstations
- External Server
- Cisco Command-Line Interface (CLI)
- Packet Tracer Simulation Mode

---

## Network Configuration

### Internal Network
- Network Address: 192.168.10.0/24
- Subnet Mask: 255.255.255.0
- Default Gateway: 192.168.10.1

### Transit Network
- Network Address: 10.0.0.0/24
- Subnet Mask: 255.255.255.0
- Router Interface: 10.0.0.1
- Firewall Outside Interface: 10.0.0.2
- Firewall Security Level: 0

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
| Firewall G1/1 (Outside) | 10.0.0.2 | N/A |
| Firewall G1/2 (Inside) | 192.168.10.1 | N/A |
| EXT-SERVER-01 | 203.0.113.10 | 203.0.113.1 |

All devices requiring Layer 3 addressing were configured using static IPv4 addresses.

The external network represents a simulated internet environment rather than a connection to the public internet.


---

## Evidence 1 - Router Configuration

The edge router was reconfigured to accommodate the newly implemented firewall. A static route was established to direct traffic destined for the internal network through the firewall.

![Router Configuration](screenshots/ROUTER-CONFIG.png)

---

## Evidence 2 - Firewall Security Zones

The firewall was configured with two security zones:

- **Inside:** Security level 100, representing the trusted internal network.
- **Outside:** Security level 0, representing the untrusted external network.

These security levels establish default traffic restrictions between the internal and external networks.

![Firewall Security Zones](screenshots/FIREWALL-SEC-ZONES.png)

---

## Evidence 3 - ICMP Connectivity Troubleshooting

### Initial Connectivity Failure

After implementing the firewall, ICMP communication between internal workstations and the external server was unsuccessful.

![Initial ICMP Failure](screenshots/BEFORE-ICMP.png)

### Troubleshooting Process

Connectivity tests were performed directly from the firewall to the internal workstation, edge router, and external server.

These tests confirmed basic connectivity between network segments and helped narrow the investigation toward firewall traffic filtering.

Using Packet Tracer Simulation Mode, the ICMP Echo Request and Echo Reply packets were analyzed.

The investigation identified that the outbound Echo Request successfully reached the external server, but the returning Echo Reply was dropped by the firewall when attempting to travel from the lower-security outside interface to the higher-security inside interface.

### Resolution

Although ICMP inspection was configured, the returning ICMP traffic continued to be blocked.

An extended Access Control List (ACL) was implemented to explicitly permit ICMP Echo Replies originating from the external server and destined for the internal network.

The ACL was applied inbound on the firewall's outside interface.

### ACL Configuration

```text
access-list OUTSIDE-IN extended permit icmp host 203.0.113.10 192.168.10.0 255.255.255.0 echo-reply

access-group OUTSIDE-IN in interface outside
```

The first command permits matching ICMP Echo Replies. The second command applies the ACL to incoming traffic on the outside interface.

![ICMP Troubleshooting Results](screenshots/POST-ICMP.png)

This configuration restored internal-to-external ICMP communication without explicitly permitting external devices to initiate ICMP Echo Requests toward the internal network.

---

## Evidence 4 - Security Validation

Security validation tests were conducted to evaluate authorized and unauthorized network communication.

### Security Test 1

![Security Test 1](screenshots/TEST1.png)

### Security Test 2

![Security Test 2](screenshots/TEST2.PNG)

### Security Test 3

![Security Test 3](screenshots/TEST3.png)

### Expected Security Policy

| Traffic Direction | Expected Result |
|---|---|
| Internal to External ICMP | Permitted |
| External to Internal Echo Request | Denied |
| Internal to Internal ICMP | Permitted |
| Matching External ICMP Echo Reply | Permitted |

---

## Technical Explanation

The Cisco ASA firewall uses security levels to establish default traffic restrictions between network interfaces.

By default, traffic initiated from a higher-security interface toward a lower-security interface is permitted, while traffic initiated from a lower-security interface toward a higher-security interface requires explicit permission.

Access Control Lists provide additional control by allowing administrators to define which traffic is permitted based on characteristics such as source address, destination address, protocol, and ICMP message type.

The ACL implemented during this unit demonstrates the principles of least privilege and implicit deny by permitting only the specified inbound ICMP traffic.

### Static Routing

The edge router was configured with a static route to the internal network through the firewall.

```text
ip route 192.168.10.0 255.255.255.0 10.0.0.2
```

The firewall was configured with a default route pointing toward the edge router.

```text
route outside 0.0.0.0 0.0.0.0 10.0.0.1
```

These configurations established routing between the internal, transit, and external networks.

### Technical Limitation

Although ICMP inspection was configured, successful stateful ICMP inspection could not be validated within the simulation.

The ACL was implemented as a workaround. It permits matching ICMP Echo Replies but does not independently verify whether an internal device initiated the corresponding request.

---

## Skills Developed

- Cisco ASA firewall configuration
- Firewall interface administration
- Network security zone implementation
- Static and default route configuration
- Access Control List configuration
- ICMP packet analysis
- Network connectivity troubleshooting
- Firewall packet filtering analysis
- Security policy validation
- Principle of least privilege
- Implicit deny
- Technical documentation and evidence collection

---

## Conclusion

During this unit, a Cisco ASA firewall was successfully integrated into the existing network to establish security boundaries between trusted and untrusted network segments.

An ICMP connectivity issue was identified, investigated, and resolved through connectivity testing, packet analysis, and restrictive ACL configuration.

This unit provided hands-on experience with firewall administration, network security policies, packet filtering, and systematic troubleshooting.

The secured network establishes the foundation for implementing a Demilitarized Zone (DMZ) in Unit 04.
