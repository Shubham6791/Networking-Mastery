# Lab 6 - Network Devices

Checked switch and router device state and configuration in Packet Tracer.

- `show mac address-table`: dynamic MACs in VLAN 1 on `Fa0/1` (`0060.5c58.4e5a`), `Fa0/2` (`0004.9a95.8489`), and `Fa0/3` (`000c.cf89.3801`)
- `show interface status`: `Fa0/1`–`Fa0/3` connected (a-full, a-100, VLAN 1); remaining ports `notconnect`
- `show vlan brief`: all ports active in default VLAN 1
- `show running-config` (Router0): IOS 16.6.4, `GigabitEthernet0/0/0` set to `192.168.1.1/24` (auto), `GigabitEthernet0/0/1`–`0/0/2` and `Vlan1` shutdown, `no service password-encryption`, `line vty 0 4` has `login` without transport/auth hardening
- Evidence: `Screenshot 2026-12-16 214339.png`, `Screenshot 2026-12-16 214417.png`, `Screenshot 2026-12-16 215137.png`, `Screenshot 2026-12-16 215231.png`
