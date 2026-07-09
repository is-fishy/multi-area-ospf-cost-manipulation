# Multi-Area OSPF – Router ID Manipulation & Cost-Based Path Control

A Cisco Packet Tracer lab demonstrating multi-area OSPF configuration across three areas, Router ID manipulation through three methods, and OSPF cost manipulation through bandwidth changes on serial and GigabitEthernet interfaces.

---

## Table of Contents

- [Overview](#overview)
- [Topology](#topology)
- [Network Addressing](#network-addressing)
- [Key Concepts Demonstrated](#key-concepts-demonstrated)
- [Lab Objectives](#lab-objectives)
- [Configuration Summary](#configuration-summary)
- [Router ID Manipulation](#router-id-manipulation)
- [Bandwidth & Cost Manipulation](#bandwidth--cost-manipulation)
- [Verification](#verification)
- [Screenshots](#screenshots)
- [Tools Used](#tools-used)
- [Related Projects](#related-projects)

---

## Overview

This lab focuses on multi-area OSPF across a three-router topology divided into three areas — Area 0 (backbone), Area 10, and Area 20. R2 acts as the Area Border Router (ABR), connecting all three areas. The lab covers OSPF process configuration, network advertisement using both the `network` command and the interface-level method, Router ID assignment through all three available methods, and OSPF cost manipulation by changing interface bandwidth values to influence path selection.

---

## Topology

```
Area 10                    Area 0                   Area 20
---------              --------------              ----------
[SW1]---R1---(Serial)---R2---[SW2]---R2---(Serial)---R3---[SW3]
```

- **Area 10**: R1–SW1 (LAN), R1–R2 (Serial WAN link)
- **Area 0** (Backbone): R2–SW2 (LAN)
- **Area 20**: R2–R3 (Serial WAN link), R3–SW3 (LAN)
- **R2 is the ABR (Area Border Router)** — connects Area 10, Area 0, and Area 20

![Topology Overview](screenshots/topology_overview.png)

---

## Network Addressing

| Network | Interface | Subnet | Purpose |
|---|---|---|---|
| R1 LAN | R1 Gig0/0 | 192.168.10.0/24 | SW1 segment |
| R2 LAN | R2 Gig0/0 | 192.168.20.0/24 | SW2 segment |
| R3 LAN | R3 Gig0/0 | 192.168.30.0/24 | SW3 segment |
| R1–R2 WAN | Ser0/1/0 | 12.0.0.0/8 | Serial point-to-point |
| R2–R3 WAN | Ser0/1/0 | 13.0.0.0/8 | Serial point-to-point |

> Note: /30 subnets are recommended for point-to-point WAN links in production environments to avoid IP address wastage. This lab uses classful addressing for demonstration purposes.

---

## Key Concepts Demonstrated

- Multi-area OSPF configuration (Area 0, Area 10, Area 20)
- ABR (Area Border Router) role — R2 connecting all three areas
- Network advertisement via `network` command and interface-level `ip ospf` command
- Router ID assignment — default, loopback, and manual methods
- OSPF cost formula: **Cost = 10^8 ÷ Bandwidth**
- Bandwidth manipulation to change OSPF metric values
- Neighbor adjacency verification (FULL state)
- Routing table analysis before and after cost changes

---

## Lab Objectives

1. Configure multi-area OSPF on all three routers across Area 0, Area 10, and Area 20
2. Identify and verify R2 as the ABR connecting all three areas
3. Observe and document the default Router ID assigned by OSPF
4. Override Router ID using a loopback interface
5. Override Router ID using the `router-id` command
6. Document default bandwidth and cost values on GigabitEthernet and Serial interfaces
7. Change bandwidth values and observe the effect on OSPF cost
8. Verify neighbor adjacencies reach FULL state
9. Confirm full network reachability via routing table and ping

---

## Configuration Summary

### R1 – OSPF Configuration (Area 10)

R1 is an internal router in Area 10. Both its LAN and WAN link belong to Area 10.

```
R1(config)# router ospf 1
R1(config-router)# network 192.168.10.0 0.0.0.255 area 10
R1(config-router)# network 12.0.0.0 0.255.255.255 area 10
```

Interface-level method (alternative, demonstrated on selected interface):

```
R1(config)# interface gig0/0/0
R1(config-if)# ip ospf 1 area 10
```

### R2 – OSPF Configuration (ABR – Area 0, Area 10, Area 20)

R2 is the ABR. It participates in all three areas, advertising each network into its correct area.

```
R2(config)# router ospf 1
R2(config-router)# network 12.0.0.0 0.255.255.255 area 10
R2(config-router)# network 192.168.20.0 0.0.0.255 area 0
R2(config-router)# network 13.0.0.0 0.255.255.255 area 20
```

### R3 – OSPF Configuration (Area 20)

R3 is an internal router in Area 20. Both its LAN and WAN link belong to Area 20.

```
R3(config)# router ospf 1
R3(config-router)# network 13.0.0.0 0.255.255.255 area 20
R3(config-router)# network 192.168.30.0 0.0.0.255 area 20
```

---

## Router ID Manipulation

OSPF assigns a Router ID using the following priority order:

1. Manually configured via `router-id` command (highest priority)
2. Highest IP address on a loopback interface
3. Highest IP address on an active physical interface (default)

### Method 1 – Default (Highest Physical Interface IP)

No manual configuration. OSPF automatically selects the highest active interface IP as the Router ID.

```
R1# show ip ospf
```

![R1 Default Router ID](screenshots/R1_router_id_ospf.png)
![R2 Default Router ID](screenshots/R2_router_id_ospf.png)
![R3 Default Router ID](screenshots/R3_router_id_ospf.png)

### Method 2 – Loopback Interface

A loopback interface is a virtual, always-up interface. Its IP takes priority over physical interfaces for Router ID selection.

```
R1(config)# interface loopback 0
R1(config-if)# ip address 1.1.1.1 255.255.255.255
```

OSPF picks up the loopback IP as the new Router ID after process restart or clear.

### Method 3 – Manual Router ID via Command

Highest priority. Overrides both loopback and physical interface IPs.

```
R1(config)# router ospf 1
R1(config-router)# router-id 1.1.1.1
```

> After changing Router ID, use `clear ip ospf process` for the change to take effect immediately.

---

## Bandwidth & Cost Manipulation

### OSPF Cost Formula

```
Cost = 10^8 ÷ Bandwidth (in bps)
```

| Interface Type | Default Bandwidth | Default OSPF Cost |
|---|---|---|
| GigabitEthernet | 1,000,000 Kbps | 1 |
| Serial | 1,544 Kbps | 64 |

### Default Values – Before Change

```
R1# show interfaces gig0/0/0
R1# show interfaces ser0/1/0
R1# show ip ospf interface brief
```

![R1 GigabitEthernet Default Bandwidth](screenshots/R1_gig_bandwidth_default.png)
![R1 Serial Default Bandwidth](screenshots/R1_ser_bandwidth_default.png)
![R1 OSPF Interface Cost Default](screenshots/R1_ospf_interface_cost_default.png)
![R2 OSPF Interface Cost Default](screenshots/R2_ospf_interface_cost_default.png)
![R3 OSPF Interface Cost Default](screenshots/R3_ospf_interface_cost_default.png)

### Routing Table – Before Bandwidth Change

```
R1# show ip route
```

![R1 Routing Table Before](screenshots/R1_routing_table_before.png)

### Bandwidth Change

Bandwidth was modified on R1's interfaces to manipulate OSPF cost values:

```
R1(config)# interface gig0/0/0
R1(config-if)# bandwidth 10000

R1(config)# interface ser0/1/0
R1(config-if)# bandwidth 500000
```

> Note: The `bandwidth` command changes the OSPF cost calculation only. It does not change actual physical link speed.

### After Bandwidth Change

```
R1# show interfaces gig0/0/0
R1# show interfaces ser0/1/0
R1# show ip ospf interface brief
```

![R1 GigabitEthernet Bandwidth Changed](screenshots/R1_gig_bandwidth_changed.png)
![R1 Serial Bandwidth Changed](screenshots/R1_ser_bandwidth_changed.png)
![R1 OSPF Interface Cost After](screenshots/R1_ospf_interface_cost_after.png)

### Routing Table – After Bandwidth Change

```
R1# show ip route
```

![R1 Routing Table After](screenshots/R1_routing_table_after.png)

---

## Verification

### Interface Status

```
R1# show ip interface brief
R2# show ip interface brief
R3# show ip interface brief
```

![R1 Interface Status](screenshots/R1_interface_status.png)
![R2 Interface Status](screenshots/R2_interface_status.png)
![R3 Interface Status](screenshots/R3_interface_status.png)

### Neighbor Adjacency – FULL State Confirmed

```
R1# show ip ospf neighbor
R2# show ip ospf neighbor
R3# show ip ospf neighbor
```

All neighbors confirmed in **FULL** state, indicating successful OSPF adjacency and database synchronization.

![R1 Neighbor Table](screenshots/R1_neighbor_table.png)
![R2 Neighbor Table](screenshots/R2_neighbor_table.png)
![R3 Neighbor Table](screenshots/R3_neighbor_table.png)

---

## Screenshots

| # | Screenshot | Description |
|---|---|---|
| 1 | topology_overview | Full Packet Tracer topology |
| 2 | R1_router_id_ospf | R1 default Router ID via show ip ospf |
| 3 | R2_router_id_ospf | R2 default Router ID via show ip ospf |
| 4 | R3_router_id_ospf | R3 default Router ID via show ip ospf |
| 5 | R1_interface_status | R1 show ip interface brief |
| 6 | R2_interface_status | R2 show ip interface brief |
| 7 | R3_interface_status | R3 show ip interface brief |
| 8 | R1_ospf_interface_cost_default | R1 default OSPF costs |
| 9 | R2_ospf_interface_cost_default | R2 default OSPF costs |
| 10 | R3_ospf_interface_cost_default | R3 default OSPF costs |
| 11 | R1_gig_bandwidth_default | R1 GigabitEthernet default bandwidth |
| 12 | R1_ser_bandwidth_default | R1 Serial default bandwidth |
| 13 | R1_routing_table_before | R1 routing table before bandwidth change |
| 14 | R1_gig_bandwidth_changed | R1 GigabitEthernet bandwidth after change |
| 15 | R1_ser_bandwidth_changed | R1 Serial bandwidth after change |
| 16 | R1_ospf_interface_cost_after | R1 OSPF costs after bandwidth change |
| 17 | R1_routing_table_after | R1 routing table after bandwidth change |
| 18 | R1_neighbor_table | R1 OSPF neighbor adjacency |
| 19 | R2_neighbor_table | R2 OSPF neighbor adjacency |
| 20 | R3_neighbor_table | R3 OSPF neighbor adjacency |

---

## Tools Used

- Cisco Packet Tracer
- Cisco IOS CLI

---

## Related Projects

- [3-Router WAN Network](https://github.com/is-fishy/3-router-wan-network)
- [Floating Static Routing Failover](https://github.com/is-fishy/floating-static-routing-failover)

- ## Author

  Ibraheem

  ## License

This project is open for academic and learning purposes. Feel free to reference or reuse it for your studies.
