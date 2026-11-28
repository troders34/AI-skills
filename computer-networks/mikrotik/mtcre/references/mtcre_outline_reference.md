# MTCRE Curriculum Reference

## Source Information
- **Source:** MikroTik Official MTCRE Training Outline
- **Source URL:** https://i.mt.lv/cdn/training_pdf/mtcre_outline_2019181161836.pdf
- **Curriculum Revision:** Official 4-module MTCRE outline (revision date not stated in PDF header)
- **Last Verified:** 2026-11-28
- **Role in Skill Architecture:** Defines the authoritative curriculum boundary (Modules 1–4). Technical behavior and CLI syntax are governed by official MikroTik RouterOS documentation; generation workflows and rubrics are defined in `SKILL.md`.

## Official MTCRE Outline Modules

**1. Static Routing**
- More specific routes
- ECMP (Equal-Cost Multi-Path)
- How to force gateway over specific interface
- Gateway reachability check and route distance
- Routing mark and route policy (Policy-Based Routing)
- Recursive next-hop and scope/target-scope usage

**2. Point-to-Point Addressing**
- Point-to-point address configuration and point-to-point subnets

**3. VPN**
- VPN definition and different types of VPN
- Site-to-site connectivity with tunnels (IPIP, EoIP, PPTP, SSTP, L2TP, PPPoE)
- VLAN and its usage, QinQ implementation
- VLAN and managed switch, VLAN and switch chip configuration on RouterBOARDs

**4. OSPF**
- OSPF definition and how OSPF protocol works (Hello protocol, Database distribution, LSA types)
- OSPF network structure (Areas, Router types)
- OSPF neighbors and neighbor states (DR and BDR election)
- External Route Distribution methods (Type 1, Type 2)
- Interface cost and interface types (broadcast, NBMA, etc.)
- SPT calculation algorithm and OSPF with multicast
- Stub, NSSA, and area ranges (route aggregation)
- Virtual links, usage, and limitations
- OSPF routing filters and limitations
