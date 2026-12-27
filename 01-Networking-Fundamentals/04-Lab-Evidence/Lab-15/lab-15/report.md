# Lab 15 - Full Duplex vs Half Duplex

Checked link speed, duplex mode, and auto-negotiation on Kali Linux, Windows, and a Packet Tracer switch.

- `sudo ethtool eth0`: `1000Mb/s`, Full duplex, auto-negotiation on, link detected
- `Get-NetAdapter` & `Get-NetAdapterAdvancedProperty`: Wi-Fi Up (`72.2 Mbps`), VirtualBox Host-Only Up (`1 Gbps`), Ethernet disconnected; Speed & Duplex set to Auto Negotiation
- `show interface` (Switch0): `Fa0/1` and `Fa0/2` up/up, Full-duplex `100Mb/s`, 0 collisions
- Evidence: `Screenshot_2026-12-18_21_41_57.png`, `Screenshot 2026-12-18 214346.png`, `Screenshot 2026-12-18 215021.png
