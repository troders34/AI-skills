# MTCNA Curriculum Reference

## Source Information
- **Source:** MikroTik Official MTCNA Training Outline
- **Source URL:** https://cdn.mikrotik.com/web-assets/training/course_outlines/MTCNA_course_outline.pdf
- **Curriculum Revision:** Last edited on September 29, 2026
- **Last Verified:** 2026-11-28
- **Role in Skill Architecture:** Defines the authoritative curriculum boundary (what topics may be assessed). Technical behavior and CLI syntax are governed by official MikroTik RouterOS documentation; generation workflows and rubrics are defined in `SKILL.md`.

## Official MTCNA Outline Modules

**1. Introduction**
- About MikroTik (RouterOS, RouterBOARD, History)
- First time accessing the router (WinBox, WebFig, Quick Set, Default config)
- RouterOS CLI (Null Modem, SSH, Telnet, New terminal)
- RouterOS CLI principles (tab, history)
- Initial configuration (WAN DHCP, LAN IP, Basic Firewall NAT)
- Upgrading RouterOS (Packages, Firmware)
- Router identity, logins, services
- Managing backups (Backup vs Export files)
- Resetting and Reinstalling (Netinstall)
- RouterOS license levels and info sources

**2. DHCP**
- DHCP server and client configuration
- Leases management and network configuration
- DHCP relay
- Address Resolution Protocol (ARP) and RouterOS ARP table

**3. Bridging**
- Bridging concepts, creating bridges, adding ports
- Bridge wireless networks (Station bridge)

**4. Routing**
- Routing concepts and route flags
- Static routing (creating, default route, managing dynamic routes)

**5. Wireless**
- 802.11 concepts (frequencies, channels, data-rates)
- Setup simple wireless link (Access Point, Station)
- Wireless security (Access list, Connect list, WPA-PSK, WPA2-PSK)
- Monitoring tools (Snooper, Registration table)

**6. Firewall**
- Firewall principles (connection tracking, chains, actions)
- Firewall Filter (protecting router input, protecting customers forward)
- Basic address-list
- Source NAT (masquerade) and Destination NAT (dst-nat, redirect)
- FastTrack

**7. QoS**
- Simple Queue (target, destinations, limits, bursting)
- PCQ configuration (pcq-rate, pcq-limit)

**8. Tunnels**
- PPP settings (profile, secret, status)
- IP pool management
- Secure local network (PPPoE client/server)
- Point-to-point addresses
- Secure remote networks (PPTP, SSTP)

**9. Misc**
- RouterOS tools (E-mail, Netwatch, Ping, Traceroute, Profiler)
- Monitoring (Interface traffic, Torch, Graphs, SNMP, The Dude)
- Contacting support (supout.rif, logs, network diagrams)
