# Lab 1 - What Is a Network?

Built a two-PC LAN connected through a Cisco 2960-24TT switch in Packet Tracer and verified Layer 2 connectivity.

- Topology & IPs: `PC0` (`192.168.10.10/24`, MAC `0090.0CB6.54B3`) and `PC1` (`192.168.10.20/24`, MAC `000C.8549.274B`) connected to `Switch0` (VLAN 1)
- Connectivity (`ping 192.168.10.20` from `PC0`): 4/4 replies, 0% loss, RTT min/max/avg = 0ms/10ms/2ms
- MAC table (`show mac address-table`): dynamic entries learned on `Fa0/1` (`0090.0cb6.54b3`) and `Fa0/2` (`000c.8549.274b`)
- Fix: added space in `ping 192.168.10.20` after `ping192.168.10.20` returned `Invalid Command.`
- Evidence: `Screenshot 2026-12-14 231417.png`, `Screenshot 2026-12-14 231504.png`, `Screenshot 2026-12-14 231530.png`, `Screenshot 2026-12-14 231557.png`, `Screenshot 2026-12-14 231715.png
