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

---

## Evidence 1 - Router Config
![RouterConfig](ROUTERCONFIG.png)

Proves connectivity between the router and 4 endpoints providing a default gateway for the endpoints to the server
---

## Evidence 2 - Rachability
![Reachability](screenshots/REACH.png)
![Reachbackability](screenshots/REACHBACK.png)

Shows that PC-01 can communicate with the routers exit path and an external connection and that the vice-versa is also possible
---

## Evidence 3 - Packet Generation 
![Generate](screenshots/GEN.png)

Simulated packet generation being sent from pc-01 to the external server.
---
## Technical explenation
The packets are created on one of the local endpoints and sent to the routers default gateway. After the router receives the packet it checks its matching route and sends it to the external server. Proving that external communication between subnets is possible for my devices.

## Skills Developed
Packet forwarding
Server setup
Ip Routing

---

## Conclusion
