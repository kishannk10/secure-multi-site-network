# Secure Multi-Site Network Design and Implementation

A simulated smart factory network built in Cisco Packet Tracer, with a head office, a branch office and an internet connection. The design keeps users connected when a core switch fails and separates guest and industrial devices from the rest of the network.

## Topology

```mermaid
graph TD
    INET[INET-SRV] --- ISP[ISP router]
    ISP --- EDGE[EDGE router: PAT]
    EDGE ---|Serial| BRANCH[BRANCH router]
    BRANCH --- BRSW[BR-SW] --- BRPC[BR-PC]
    EDGE --- CORE1[CORE1: L3 switch]
    EDGE --- CORE2[CORE2: L3 switch]
    CORE1 ===|EtherChannel and routed link| CORE2
    CORE1 === ACC1[ACC1]
    CORE1 === ACC2[ACC2]
    CORE2 === ACC1
    CORE2 === ACC2
    ACC1 --- CAM[CAM1, CAM2]
    ACC1 --- PLC[PLC1]
    ACC2 --- USERS[OFFICE-PC, GUEST-PC]
    ACC2 --- SRV[HQ-SRV]
```

## Features

- **VLANs and subnetting:** VLSM, 802.1Q trunks and inter-VLAN routing on Layer 3 switches
- **Gateway redundancy:** HSRP with priority, preempt and interface tracking, load shared between the two cores
- **Layer 2 resilience:** Rapid PVST+ and LACP EtherChannel
- **Routing and services:** OSPF (area 0), PAT, DHCP and DNS
- **Security:** ACLs, port security, BPDU guard, unused ports shut down and SSH management access

## VLAN and IP plan

| VLAN | Name | Network | Gateway | HSRP Active |
|---|---|---|---|---|
| 10 | VISION | 192.168.10.0/26 | 192.168.10.1 | CORE1 |
| 20 | PLC | 192.168.20.0/27 | 192.168.20.1 | CORE1 |
| 30 | OFFICE | 192.168.30.0/24 | 192.168.30.1 | CORE2 |
| 40 | GUEST | 192.168.40.0/25 | 192.168.40.1 | CORE2 |
| 50 | SERVERS | 192.168.50.0/28 | 192.168.50.1 | CORE2 |
| 99 | MGMT | 192.168.99.0/28 | 192.168.99.1 | CORE1 |

The branch LAN is 192.168.60.0/26.

## Access rules

| Source | Allowed | Blocked |
|---|---|---|
| Cameras and PLC | Internal networks | Internet |
| Guests | Internet and DNS | Other internal networks |
| SSH to network devices | Office and management networks | All other sources |

## Tests

| Test | Result |
|---|---|
| Office and branch PCs reach the HQ server | Pass |
| Office PC reaches the internet server | Pass |
| Guest PC to HQ server | Blocked as intended |
| Camera to internet server | Blocked as intended |
| CORE2 uplink shut down | CORE1 took over the gateway |
| All CORE2 links shut down | Internet still reachable through CORE1 |

## Problems solved

- **Suspended EtherChannel ports:** checked with `show etherchannel summary`, rebuilt the port channel and reloaded the switch.
- **Wrong HSRP Active core:** the cores still treated their uplinks as down; bouncing the uplink restored the priority.
- **Flapping OSPF neighbour:** cleared by reloading the affected core switch.

## How to open

Open the `.pkt` file in a recent version of Cisco Packet Tracer. Useful checks:

```
show standby brief
show etherchannel summary
show ip ospf neighbor
show ip nat translations
```
