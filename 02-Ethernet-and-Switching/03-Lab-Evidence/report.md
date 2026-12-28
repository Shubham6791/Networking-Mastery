# Network Verification & Audit Report

**Author:** [Your Name]  
**Date:** December 28, 2026  
**Lab Environment:** Cisco Packet Tracer (`module 1 lab 2.pkt`)  

---

## Table of Contents
- [1. Topology & End-Host IP Configuration](#1-topology--end-host-ip-configuration)
- [2. VLANs, Switch Ports & MAC Address Learning](#2-vlans-switch-ports--mac-address-learning)
- [3. Trunking & LACP EtherChannel](#3-trunking--lacp-etherchannel)
- [4. Spanning Tree Protocol (STP)](#4-spanning-tree-protocol-stp)
- [5. Port Security](#5-port-security)
- [6. Inter-VLAN Connectivity & Packet Inspection](#6-inter-vlan-connectivity--packet-inspection)
- [7. Audit Summary & Observations](#7-audit-summary--observations)

---

## 1. Topology & End-Host IP Configuration

The network topology consists of one router (**Router0** / ISR4321), three Layer 2 switches (**Switch0** / hostname `sw1`, **Switch1** / hostname `sw2`, and **Switch2** / hostname `sw3`), and three end hosts (**PC2**, **PC0**, and **PC1**). Static IPv4 configurations were verified on each host:

| Host Device | Connected Switch & Port | Assigned VLAN | IPv4 Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **PC2** | `sw1` (`Fa0/1`) | VLAN 10 (`user_a`) | `192.168.10.11` | `255.255.255.0` | `192.168.10.1` |
| **PC0** | `sw2` (`Fa0/1`) | VLAN 20 (`user_b`) | `192.168.20.11` | `255.255.255.0` | `192.168.20.1` |
| **PC1** | `sw3` (`Fa0/1`) | VLAN 30 (`user_c`) | `192.168.30.11` | `255.255.255.0` | `192.168.30.1` |

> **Evidence Note:** Add your topology and PC IP configuration screenshots in an `images/` folder in your repository (e.g., `![Topology](images/topology.png)`).

---

## 2. VLANs, Switch Ports & MAC Address Learning

- **VLAN & Interface Status:** Running `show vlan brief` and `show interface status` on `sw1`, `sw2`, and `sw3` confirmed that **VLAN 10 (`user_a`)**, **VLAN 20 (`user_b`)**, **VLAN 30 (`user_c`)**, and **VLAN 999 (`native_unused`)** are active. Each PC access port (`Fa0/1` on each switch) is in a `connected` state (`a-full`, `a-100`) and assigned to its proper data VLAN.
- **MAC Address Table:** Running `show mac address-table` on `sw1` after generating network traffic confirmed dynamic and static MAC address learning across all active VLANs:
  - **PC2 MAC (`0060.5cec.2c96`):** Mapped statically (`STATIC`) to `Fa0/1` on VLAN 10.
  - **Router0 MAC (`0010.1128.2801`):** Learned dynamically (`DYNAMIC`) on `Gig0/1` across VLANs 10, 20, 30, and 999.
  - **Neighbor Switch MACs:** Learned dynamically across `Po1` (`00d0.d34a.d47b`) and `Fa0/2` (`00e0.a3ab.3002`).

---

## 3. Trunking & LACP EtherChannel

- **802.1Q Trunks:** Output from `show interface trunk` on `sw1` (`Po1`, `Fa0/2`, `Gig0/1`) and `sw2` (`Po1`, `Fa0/2`) confirmed active `802.1q` trunking (`mode on`) using **Native VLAN 999**, with **VLANs 10, 20, 30, and 999** allowed and forwarding.
- **LACP EtherChannel:** Running `show etherchannel summary` on both `sw1` and `sw2` confirmed that **Port-channel 1 (`Po1`)** is active and in use (`SU`), bundling physical interfaces **`Fa0/23(P)`** and **`Fa0/24(P)`** via **LACP**.

```text
Group  Port-channel  Protocol    Ports
------+-------------+-----------+-----------------------------------------------
1      Po1(SU)         LACP      Fa0/23(P)   Fa0/24(P)
```

> **Note on `show lacp neighbor`:** Cisco Packet Tracer's 2960 switch IOS does not support the `show lacp neighbor` command. LACP neighbor negotiation was verified via the active `(P)` port flags in `show etherchannel summary` and live LACP frames observed in Simulation Mode.

---

## 4. Spanning Tree Protocol (STP)

Running `show spanning-tree` on `sw1` confirmed a loop-free IEEE 802.1D Spanning Tree topology across VLANs 10, 20, 30, and 999:

- **Root Bridge:** The switch with Bridge MAC **`0001.6450.C8A6`** (`sw2`, Priority `32768 + sys-id-ext`) is elected as the **Root Bridge**.
- **Port Roles & States on `sw1`:**
  - `Po1`: **Root Port (`Root FWD`, Cost 12)** pointing toward the Root Bridge.
  - `Fa0/1` (VLAN 10), `Fa0/2`, and `Gig0/1`: **Designated Ports (`Desg FWD`)**.
  - Redundant inter-switch paths are automatically blocked by STP to prevent Layer 2 switching loops.

---

## 5. Port Security

Output from `show port-security interface fa0/1` and `show port-security address` on `sw1` confirmed that port security is properly enforced on the user access port:

- **Port Security:** `Enabled` (`Secure-up`)
- **Maximum MAC Addresses:** `1`
- **Violation Mode:** `Restrict` (Security Violation Count: `0`)
- **Learned Secure MAC:** `0060.5CEC.2C96` (Type: `SecureSticky`, VLAN 10)

---

## 6. Inter-VLAN Connectivity & Packet Inspection

- **Connectivity Tests:** Command-line ping tests (`ping 192.168.10.1` with `4/4` replies, `<1ms`, `TTL=255`) and cross-VLAN Simulation Mode tests (ICMP traffic from `192.168.10.11` to `192.168.30.11` and `PC1` to `PC2`) confirmed full Router-on-a-Stick inter-VLAN routing through **Router0 (`GigabitEthernet0/0/0`)**.
- **Packet Tracer Simulation Mode Note:** Because this lab was built in **Cisco Packet Tracer**, Packet Tracer's built-in **Simulation Mode** was used in place of Wireshark. Inspecting Inbound/Outbound PDU details verified:
  1. **ARP Resolution:** `Router0` (`0010.1128.2801`) broadcasting an 802.1Q-tagged ARP request (`Src IP: 192.168.30.1` -> `Dest IP: 192.168.30.11`) through `sw1` and `sw3` to resolve PC1's MAC address.
  2. **ICMP Frame Delivery:** `PC2` (`192.168.10.11`, MAC `0060.5CEC.2C96`) encapsulating an ICMP Echo Request (Type 8) destined for `192.168.30.11` and forwarding it to its default gateway MAC (`0010.1128.2801`).

---

## 7. Audit Summary & Observations

- **Verified Observation:** All trunk links consistently enforce Native VLAN 999 and restrict allowed traffic to VLANs 10, 20, 30, and 999. LACP EtherChannel (`Po1`) successfully aggregates `Fa0/23` and `Fa0/24` between `sw1` and `sw2`, and Sticky Port Security (`Restrict` mode) is actively protecting `sw1 Fa0/1` with zero violations.
- **Configuration Finding:** On `sw1`, `Fa0/2` and `Fa0/23` have port security disabled (`Secure-down`), which is expected and proper since those interfaces serve as trunk/EtherChannel uplinks rather than end-host access ports. No security vulnerabilities or misconfigurations were identified during this audit.

