# Lab 2 - Network Components

Checked interfaces, routes, and MAC/VLAN tables on Kali Linux and a Packet Tracer switch.

- `ip link show`: `lo`, `eth0` (`08:00:27:68:33:fd`), and `eth1` (`08:00:27:59:eb:5c`) UP
- `ip route show`: default route `10.0.2.2` via `eth0` (`10.0.2.15`)
- `show mac address-table`: dynamic MACs learned in VLAN 1 on `Fa0/1` (`0001.4210.b499`) and `Fa0/2` (`0007.ec99.2b94`)
- `show vlan brief`: all ports active in default VLAN 1
- Fix: retried with `show vlan brief` after the `show vlan breif` typo
- Evidence: `Screenshot_2026-12-14_23_38_28.png`, `Screenshot 2026-12-14 234849.png`
