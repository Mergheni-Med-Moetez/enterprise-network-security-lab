# Enterprise Network Security Lab

Multi-site enterprise network simulation (**HQ + Branch**) designed to practice VLAN segmentation, Layer 2 hardening, dynamic routing, gateway redundancy, ACL filtering, and packet-level traffic auditing.

## Architecture Overview
<!-- Export your Draw.io diagram as diagrams/topology.png, then uncomment the line below: -->
<!-- ![HQ + Branch Network Topology](diagrams/topology.png) -->

- **HQ (OSPF Area 0):** 2 routers (`R1-HQ`, `R2-HQ` for HSRP active/standby) + 2 switches (`SW1-HQ`, `SW2-HQ`)
- **Branch (OSPF Area 1):** 1 router (`R3-BR`) + 1 switch (`SW1-BR`)
- **WAN Transit:** Point-to-point `/30` link connecting HQ to Branch

## VLSM Addressing Plan (`10.10.0.0/22`)

| Site / OSPF Area | VLAN | Role (Needed Hosts) | Subnet / CIDR | Subnet Mask | Usable Range | Gateway |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **HQ (Area 0)** | 10 | HQ Users (100) | `10.10.0.0/25` | `255.255.255.128` | `.1` – `.126` | `10.10.0.1` |
| **HQ (Area 0)** | 20 | HQ Guests Wi-Fi (50) | `10.10.0.128/26` | `255.255.255.192` | `.129` – `.190` | `10.10.0.129` |
| **HQ (Area 0)** | 40 | HQ Servers (25) | `10.10.0.192/27` | `255.255.255.224` | `.193` – `.222` | `10.10.0.193` |
| **HQ (Area 0)** | 99 | HQ Management (14) | `10.10.0.224/28` | `255.255.255.240` | `.225` – `.238` | `10.10.0.225` |
| **Branch (Area 1)** | 30 | Branch Users (50) | `10.10.2.0/26` | `255.255.255.192` | `.1` – `.62` | `10.10.2.1` |
| **Branch (Area 1)** | 99 | Branch Management (14) | `10.10.2.64/28` | `255.255.255.240` | `.65` – `.78` | `10.10.2.65` |
| **WAN Transit** | — | HQ ↔ Branch Link (2) | `10.10.3.0/30` | `255.255.255.252` | `.1` – `.2` | Point-to-point |

> Reserved for expansion: `10.10.0.240/28` and `10.10.1.0/24`.

## Repository Structure
- `diagrams/` — Draw.io source and exported topology images
- `configs/` — Router and switch running configurations
- `pcaps/` — Wireshark captures used for verification and analysis

## Roadmap
- [x] Initialize repository structure and VLSM addressing plan
- [ ] Export HQ + Branch topology diagram (`diagrams/topology.png`)
- [ ] Configure VLANs, 802.1Q trunks, Port-Security, and DHCP Snooping
- [ ] Configure multi-area OSPF, HSRP, NAT/PAT, and inter-VLAN ACLs
- [ ] Harden devices (SSHv2, banners, unused ports) and add Wireshark analysis