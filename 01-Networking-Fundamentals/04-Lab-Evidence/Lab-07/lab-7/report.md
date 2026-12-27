# Lab 7 - OSI Model (Seven Layers)

Captured traffic on `eth0` in Wireshark and mapped protocol layers using display filters.

- `arp` (Layer 2): resolved gateway `10.0.2.2` to MAC `52:54:00:12:35:00`
- `icmp` (Layer 3): Echo requests from `10.0.2.15` to `192.168.56.255` (no response found)
- `tcp` (Layer 4): saw `[SYN]`, `[TCP Retransmission]`, and `[RST, ACK]` on port 80 (`192.168.0.109`, `192.168.56.255`), plus TLSv1.2 traffic on port 443 (`142.251.153.120`)
- `udp` (Layer 4): saw UDP port 443, QUIC, and DNS traffic
- `dns` (Layer 7 over UDP 53): A/AAAA queries and responses between `10.0.2.15` and `192.168.0.1` (e.g., `play.google.com`, `ssl.gstatic.com`)
- `tls` (Layer 6/7): encrypted TLSv1.2 Application Data and QUIC packets (`142.251.153.120`, `192.178.193.95`)
- Evidence: `Screenshot_2026-12-17_21_59_01.png`, `Screenshot_2026-12-17_21_59_47.png`, `Screenshot_2026-12-17_22_01_05.png`, `Screenshot_2026-12-17_22_01_29.png`, `Screenshot_2026-12-17_22_01_46.png`, `Screenshot_2026-12-17_22_02_08.png`
