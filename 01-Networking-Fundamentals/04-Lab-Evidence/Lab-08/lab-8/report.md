# Lab 8 - TCP/IP Model

Captured and inspected TCP/IP protocol traffic on `eth0` in Wireshark.

- TCP handshake: `37940 -> 443` (`[SYN]`, `[SYN, ACK]`, `[ACK]`) to `192.178.211.84`, followed by TLSv1.3 Client Hello (`accounts.google.com`)
- UDP / DNS / QUIC: DNS queries/responses for `accounts.google.com` via `192.168.0.1` and QUIC traffic to `142.251.152.119`
- ICMP: echo requests and replies between `10.0.2.15` and `192.168.0.109`
- IPv6: Neighbor Solicitation/Advertisement, Router Advertisement (`ff02::1`), multicast (`ff02::16`), and ICMPv6 Destination Unreachable (`No route to destination`)
- Evidence: `Screenshot_2026-12-17_22_14_19.png`, `Screenshot_2026-12-17_22_15_25.png`, `Screenshot_2026-12-17_22_15_57.png`, `Screenshot_2026-12-17_22-16-51.png`
