# VLAN and Inter-VLAN Routing Project using Cisco Packet Tracer

A Cisco Packet Tracer networking project that demonstrates VLAN configuration, trunking, and inter-VLAN routing using a multilayer switch and an access switch.

##  Diagram

<img width="782" height="364" alt="image" src="https://github.com/user-attachments/assets/c4cf5d1b-c0b6-46a2-a8b8-47d82a505d86" />


---

## Table of Contents

- [Project Overview](#project-overview)
- [Objectives](#objectives)
- [Devices Used](#devices-used)
- [Topology Description](#topology-description)
- [VLAN Plan](#vlan-plan)
- [IP Addressing Plan](#ip-addressing-plan)
- [Configuration Steps](#configuration-steps)
- [Testing and Verification](#testing-and-verification)
- [Expected Result](#expected-result)
- [Project Structure](#project-structure)
- [Requirements](#requirements)
- [Notes](#notes)
- [Future Improvements](#future-improvements)

---

## Project Overview

This project builds a small VLAN-based network with two switches and six PCs. The access switch connects end devices, while the multilayer switch provides inter-VLAN routing.

The network is divided into at least two VLANs:

- **VLAN 10**
- **VLAN 20**

A trunk link between the switches allows VLAN traffic to pass between the access layer and the multilayer switch.

---

## Objectives

- Create VLANs on a switch
- Assign access ports to VLANs
- Configure a trunk link between switches
- Configure Switch Virtual Interfaces (SVIs)
- Enable inter-VLAN routing
- Test communication within and between VLANs
- Verify VLAN and trunk configuration

---

## Devices Used

| Device | Name | Purpose |
|---|---|---|
| Multilayer Switch | Switch0 | Provides inter-VLAN routing |
| Switch | Switch1 | Connects PCs and assigns access ports |
| PC | PC0 | End device |
| PC | PC1 | End device |
| PC | PC2 | End device |
| PC | PC3 | End device |
| PC | PC4 | End device / test host |
| PC | PC5 | End device / test host |

---

## Topology Description

### Central Access Switch

`Switch1` acts as the central access switch and connects directly to all PCs.

### Multilayer Switch

`Switch0` connects to `Switch1` and is responsible for routing between VLANs.

### Trunk Link

The link between Switch0 and Switch1 should be configured as a trunk so that multiple VLANs can pass through it.

### Logical Topology

```text
                 Switch0
             Multilayer Switch
                    |
                 Trunk Link
                    |
                  Switch1
          /-------/  |  \-------\
        PC4       PC0 PC1     PC5
                   PC2 PC3
```

---

## VLAN Plan

The image labels two VLAN groups: **VLAN 10** and **VLAN 20**. A suggested assignment is:

| VLAN | Name | Suggested PCs |
|---|---|---|
| VLAN 10 | vlan-10 | PC0, PC1 |
| VLAN 20 | vlan-20 | PC2, PC3 |
| To be defined | Test / Management | PC4, PC5 |

> The exact port and VLAN assignment for PC4 and PC5 depends on your Packet Tracer configuration.

---

## IP Addressing Plan

> The topology image does not include IP addresses. The following plan is a suggested example only.

| VLAN | Network | Gateway | Suggested PC IPs |
|---|---|---|---|
| VLAN 10 | 192.168.10.0/24 | 192.168.10.1 | 192.168.10.10–192.168.10.20 |
| VLAN 20 | 192.168.20.0/24 | 192.168.20.1 | 192.168.20.10–192.168.20.20 |

### Example PC Configuration

**PC0 — VLAN 10**

```text
IP Address:      192.168.10.10
Subnet Mask:     255.255.255.0
Default Gateway: 192.168.10.1
```

**PC2 — VLAN 20**

```text
IP Address:      192.168.20.10
Subnet Mask:     255.255.255.0
Default Gateway: 192.168.20.1
```

---

## Configuration Steps

### 1. Configure VLANs on Switch1

```text
Switch1> enable
Switch1# configure terminal
Switch1(config)# vlan 10
Switch1(config-vlan)# name vlan-10
Switch1(config-vlan)# exit
Switch1(config)# vlan 20
Switch1(config-vlan)# name vlan-20
```

### 2. Configure the Trunk Port on Switch1

Replace `fa0/1` with the actual interface connected to Switch0:

```text
Switch1(config)# interface fastEthernet 0/1
Switch1(config-if)# switchport mode trunk
Switch1(config-if)# switchport trunk allowed vlan 10,20
```

### 3. Configure Access Ports on Switch1

Example for VLAN 10 ports:

```text
Switch1(config)# interface range fastEthernet 0/2-3
Switch1(config-if-range)# switchport mode access
Switch1(config-if-range)# switchport access vlan 10
```

Example for VLAN 20 ports:

```text
Switch1(config)# interface range fastEthernet 0/4-5
Switch1(config-if-range)# switchport mode access
Switch1(config-if-range)# switchport access vlan 20
```

### 4. Configure VLANs on Switch0

```text
Switch0> enable
Switch0# configure terminal
Switch0(config)# vlan 10
Switch0(config-vlan)# name vlan-10
Switch0(config-vlan)# exit
Switch0(config)# vlan 20
Switch0(config-vlan)# name vlan-20
```

### 5. Configure the Trunk Port on Switch0

```text
Switch0(config)# interface fastEthernet 0/1
Switch0(config-if)# switchport mode trunk
Switch0(config-if)# switchport trunk allowed vlan 10,20
```

### 6. Configure Switch Virtual Interfaces

```text
Switch0(config)# interface vlan 10
Switch0(config-if)# ip address 192.168.10.1 255.255.255.0
Switch0(config-if)# no shutdown
Switch0(config-if)# exit

Switch0(config)# interface vlan 20
Switch0(config-if)# ip address 192.168.20.1 255.255.255.0
Switch0(config-if)# no shutdown
```

### 7. Enable IP Routing

```text
Switch0(config)# ip routing
```

### 8. Configure PCs

Set the IP address, subnet mask, and default gateway according to the VLAN plan.

### 9. Save the Configuration

```text
Switch0# copy running-config startup-config
Switch1# copy running-config startup-config
```

---

## Testing and Verification

### Verify VLANs

On both switches:

```text
show vlan brief
```

### Verify Trunk Status

```text
show interfaces trunk
show interfaces status
```

### Verify Switch0 Routing

```text
show ip interface brief
show ip route
```

### Test Same-VLAN Communication

From PC0, ping PC1:

```text
ping 192.168.10.11
```

From PC2, ping PC3:

```text
ping 192.168.20.11
```

### Test Inter-VLAN Communication

From PC0, ping PC2:

```text
ping 192.168.20.10
```

From PC2, ping PC0:

```text
ping 192.168.10.10
```

---

## Expected Result

- VLAN 10 and VLAN 20 exist on both switches
- Access ports are assigned to the correct VLANs
- The Switch0–Switch1 link is in trunking mode
- VLAN 10 and VLAN 20 SVIs are configured on Switch0
- IP routing is enabled on Switch0
- PCs in the same VLAN can communicate
- PCs in different VLANs can communicate through Switch0

---

## Project Structure

```text
vlan-network-topology/
├── README.md
├── topology.png
└── vlan-network-topology.pkt   # Add your Packet Tracer file here
```

> The `.pkt` file is not included in this repository. Add your saved Cisco Packet Tracer project before sharing the complete project.

---

## Requirements

- Cisco Packet Tracer
- Multilayer switch or router-on-a-stick configuration
- Basic knowledge of VLANs
- Basic knowledge of trunking
- Basic knowledge of IP addressing and routing

---

## Notes

- The image shows a multilayer switch named Switch0 and an access switch named Switch1.
- PC4 and PC5 are connected to Switch1, but their VLAN assignment should be confirmed in the actual lab.
- Interface numbers in the examples are placeholders. Replace them with the interfaces used in your topology.
- The topology image is included as `topology.png`.

---

## Future Improvements

- Add a management VLAN
- Configure DHCP for each VLAN
- Configure VLAN trunking protocol
- Add router-on-a-stick as an alternative
- Configure SSH access on switches
- Add port security
- Configure spanning-tree protections
- Add a web server in one VLAN for inter-VLAN testing
