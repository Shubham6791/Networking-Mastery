# Lab 16 - Wired vs Wireless

Compared wired and wireless network interfaces on Kali Linux and Windows.

- Kali Linux (`ip -br link`, `nmcli device status`): `eth0` connected (`Wired connection 1`), `eth1` UP but disconnected; `nmcli device wifi list` and `iw dev` returned no wireless interfaces (VM has no Wi-Fi adapter passed through)
- Windows (`Get-NetAdapter`): Wi-Fi Up (`72.2 Mbps`, `24-FD-52-76-B0-CA`), VirtualBox Host-Only Up (`1 Gbps`, `0A-00-27-00-00-04`), Ethernet disconnected (`0 bps`)
- Evidence: `Screenshot_2026-12-18_21_46_47.png`, `Screenshot 2026-12-18 214346.png`
