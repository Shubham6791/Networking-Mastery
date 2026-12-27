# Lab 02 – Network Components

## 1. Objective

To identify network interfaces, inspect network configuration, understand routing information, and examine network infrastructure components using Kali Linux and Cisco Packet Tracer.

## 2. Lab Environment

- Operating System: Kali Linux
- Network Simulation: Cisco Packet Tracer
- Network Device: Cisco Catalyst 2960-24TT Switch
- Tools: Linux networking commands and Cisco IOS CLI

## 3. Procedure A – Inspect Kali Linux Network Interfaces

### Commands Executed

```bash
ip link show
ip route show
```

### Observations

The `ip link show` command displayed three network interfaces:

| Interface | State | Description |
|---|---|---|
| lo | UNKNOWN | Loopback interface |
| eth0 | UP | Ethernet network interface |
| eth1 | UP | Ethernet network interface |

Both Ethernet interfaces were shown as UP.

### Routing Table Analysis

The `ip route show` command displayed:

```text
default via 10.0.2.2 dev eth0 proto dhcp src 10.0.2.15
10.0.2.0/24 dev eth0 proto kernel scope link src 10.0.2.15
```

Interpretation:

- Default gateway: `10.0.2.2`
- Active route interface: `eth0`
- Kali source IP: `10.0.2.15`
- Connected network: `10.0.2.0/24`

This indicates that Kali Linux has a default route through eth0.

## 4. Procedure B – Inspect Cisco Packet Tracer Switch

The following Cisco IOS commands were executed:

```cisco
enable
show mac address-table
show vlan brief
```

### MAC Address Table

The switch displayed the following dynamically learned MAC addresses:

| VLAN | MAC Address | Type | Port |
|---|---|---|---|
| 1 | 0001.4210.b499 | Dynamic | Fa0/1 |
| 1 | 0007.ec99.2b94 | Dynamic | Fa0/2 |

### Interpretation

- The switch dynamically learned two MAC addresses.
- The first MAC address was associated with FastEthernet0/1.
- The second MAC address was associated with FastEthernet0/2.
- Both entries belonged to VLAN 1.

### VLAN Table Analysis

The `show vlan brief` command displayed:

| VLAN ID | VLAN Name | Status |
|---|---|---|
| 1 | default | active |
| 1002 | fddi-default | active |
| 1003 | token-ring-default | active |
| 1004 | fddinet-default | active |
| 1005 | trnet-default | active |

The default VLAN was active, and the switch access ports were listed under VLAN 1.

## 5. Key Observations

1. Kali Linux identified its available network interfaces.
2. Both Ethernet interfaces were in the UP state.
3. The routing table showed the default gateway and connected network.
4. The Cisco switch dynamically learned MAC addresses.
5. Both learned MAC addresses were associated with separate switch ports.
6. VLAN 1 was active and contained the displayed access ports.

## 6. Learning Outcomes

After completing the observed practical activities, I learned:

- How to inspect Linux network interfaces.
- How to read a Linux routing table.
- How to identify a default gateway.
- How switches dynamically learn MAC addresses.
- How to inspect a switch MAC address table.
- How to identify VLANs using Cisco IOS commands.

## 7. Conclusion

This practical demonstrated how to inspect network interfaces and routing information in Kali Linux and examine MAC address learning and VLAN information on a Cisco switch.

The captured evidence confirms successful execution of the displayed commands.

## 8. Evidence

Screenshots are available in the `Screenshots/` directory:

- Kali Linux network interface inspection.
- Kali Linux routing table.
- Cisco switch MAC address table.
- Cisco switch VLAN table.

## 9. Pending Verification

The following workbook activities still require evidence:

- `ip addr show`
- `ip -br link`
- `lspci | grep -i ethernet`
- `show interfaces status`

## 10. Lab Status

**Status: Partially Completed – Pending Verification**
