# Lab 14 - Bandwidth, Throughput and Latency

Tested latency, iperf3 throughput, and TCP retransmissions between Kali Linux (`10.0.2.15`) and Windows host (`192.168.0.109`).

- `ping -c 4 192.168.0.109`: 0% loss, RTT min/avg/max/mdev = 1.354/1.466/1.650/0.110 ms
- `iperf3` (10s, TCP port 5201): ~293 Mbits/sec sender (350 MB) / ~287 Mbits/sec receiver (343 MB), 0 retransmissions
- Wireshark (`tcp.analysis.retransmission`): repeated `[SYN]` retransmissions to `8.8.8.8:80` (no response/blocked)
- Evidence: `Screenshot_2026-12-18_20-58-20.png`, `Screenshot 2026-12-18 212945.png`, `Screenshot 2026-12-18 213041.png`, `Screenshot_2026-12-18_21_38_20.png`
