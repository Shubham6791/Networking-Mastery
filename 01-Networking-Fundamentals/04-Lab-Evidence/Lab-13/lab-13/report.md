# Lab 13 - Collision & Broadcast Domains

Configured VLAN segmentation on a Packet Tracer switch and tested Layer 2 reachability from PC2.

- VLANs & ports: created VLAN 10 (`dipartment_a` on `Fa0/1`, `Fa0/2`) and VLAN 20 (`dipartment_b` on `Fa0/3`, `Fa0/4`) in access mode; remaining ports stayed in default VLAN 1
- Ping checks from PC2: `192.168.1.20` replied (0% loss, avg 2ms), while `192.168.1.40` and `192.168.1.30` timed out (100% loss) across VLAN/segment boundaries
- Fix: retried `configure terminal` after the `configure trminal` typo
- Evidence: `Screenshot 2026-12-18 000611.png`, `Screenshot 2026-12-18 000628.png`, `Screenshot 2026-12-18 000959.png`[cite: 50, 51, 52]
