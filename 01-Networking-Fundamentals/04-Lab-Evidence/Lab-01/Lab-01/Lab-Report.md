# Lab 01 – Basic LAN Setup and Connectivity Testing

## 1. Objective

To create a basic Local Area Network (LAN) using Cisco Packet Tracer, configure static IPv4 addresses on two PCs, test communication between them, and examine the switch MAC address table.

## 2. Lab Environment

- **Software:** Cisco Packet Tracer
- **Network Device:** Cisco Catalyst 2960-24TT Switch
- **End Devices:** PC0 and PC1
- **Cable Type:** Copper Straight-Through
- **Network Type:** Local Area Network (LAN)
- **Topology:** Star topology

## 3. IP Address Configuration

The following static IPv4 addresses were configured:

| Device | IPv4 Address | Subnet Mask |
|---|---|---|
| PC0 | 192.168.10.10 | 255.255.255.0 |
| PC1 | 192.168.10.20 | 255.255.255.0 |

Both devices belong to the same subnet: `192.168.10.0/24`.

## 4. Lab Procedure

### Step 1: Network Topology Setup
- Added two PCs (PC0 and PC1) to the Packet Tracer workspace.
- Added one Cisco 2960-24TT switch.
- Connected both PCs to the switch using Copper Straight-Through cables.
- Verified that the link indicators were green.

### Step 2: Static IP Configuration
- Opened PC0 configuration and assigned `192.168.10.10/24`.
- Opened PC1 configuration and assigned `192.168.10.20/24`.
- Verified the IP addresses and subnet masks.

### Step 3: Connectivity Testing

Executed the following command from PC0:

```bash
ping 192.168.10.20
```

**Observed result:**
- Packets sent: 4
- Packets received: 4
- Packets lost: 0
- Packet loss: 0%

The successful ping confirmed IP connectivity between the two PCs.

### Step 4: MAC Address Table Verification

Executed the following command on the switch CLI:

```cisco
show mac address-table
```

**Observed MAC address table entries:**

| VLAN | MAC Address | Type | Port |
|---|---|---|---|
| 1 | 0090.0C86.54B3 | Dynamic | Fa0/1 |
| 1 | 000C.8549.274B | Dynamic | Fa0/2 |

The switch dynamically learned the MAC addresses of the connected PCs and associated them with their respective switch ports.

## 5. Observations

1. Both PCs were successfully connected to the same Layer 2 switch.
2. Both PCs were configured in the same IPv4 subnet.
3. The ping test completed successfully with zero packet loss.
4. The switch learned the connected devices' source MAC addresses dynamically.
5. The MAC address table associated the devices with FastEthernet ports Fa0/1 and Fa0/2.

## 6. Learning Outcomes

After completing this lab, I learned:

- How to create a basic LAN topology in Cisco Packet Tracer.
- How to configure static IPv4 addresses.
- How subnet masks determine whether devices belong to the same subnet.
- How to use the `ping` command to test network connectivity.
- How Ethernet switches learn MAC addresses dynamically.
- How to inspect a switch MAC address table using Cisco IOS commands.

## 7. Conclusion

A basic LAN was successfully configured using two PCs and a Cisco 2960 switch. Both PCs communicated successfully within the same subnet, and the switch dynamically learned their MAC addresses.

The practical demonstrated basic Ethernet switching, IPv4 addressing, ICMP connectivity testing, and MAC address learning.

## 8. Evidence

Screenshots documenting the following activities are available in the `Screenshots/` directory:

- Network topology in Cisco Packet Tracer.
- Static IP configuration of PC0.
- Static IP configuration of PC1.
- Successful ping connectivity test.
- Switch MAC address table verification.

## 9. Lab Status

**Status:** Completed
