# Cisco-Packet-Tracer-project-16-Switch-Configuration-Lab-VLANs-30-40-Inter-VLAN-Routing-DHCP-Server-
I’m happy to share a hands‑on networking project – a switch configuration lab built in Cisco Packet Tracer. The topology includes a multilayer switch (Cisco 360‑24PS), a Layer 2 switch (2960‑24TT), multiple laptops, a PC, and a DHCP server.

![image alt](https://github.com/Sameera54321/Cisco-Packet-Tracer-project-16-Switch-Configuration-Lab-VLANs-30-40-Inter-VLAN-Routing-DHCP-Server-/blob/main/switch%20configer.jpg?raw=true)

## 📌 Summary

### Switch Configuration Lab is a Cisco Packet Tracer simulation that teaches VLAN configuration, trunking, and inter‑VLAN routing using a multilayer switch. The topology includes:

    1 multilayer switch – Cisco 360‑24PS (acts as the routing core with SVIs)

    1 Layer 2 switch – Cisco 2960‑24TT (access layer)

    Multiple end devices – laptops (Laptop0–Laptop8), a PC (PCD)

    1 DHCP server (DHCPSRV) – can be a server or a laptop configured as a DHCP server

    Two VLANs – VLAN 30 and VLAN 40 (plus native VLAN 1)

### Typical VLAN & IP assignment :

| VLAN | Name/Dept | Subnet | SVI IP (Gateway) | End Devices |
| :--- | :--- | :--- | :--- | :--- |
| 30 | HR | 192.168.30.0/24 | 192.168.30.1 | Laptop0, Laptop1, Laptop2, etc.|
| 40 | Finance | 192.168.20.0/24 | 192.168.40.1 | Laptop3, Laptop5, Laptop6, PCD |
| 500 | Management | 192.168.50.0/24 | 192.168.50.1 | Admin-PC |

### Key configurations:

    On the Layer 2 switch (Switch2):

        Create VLANs 30 and 40

        Assign access ports to appropriate VLANs for end devices

        Configure trunk port (connected to multilayer switch) with switchport mode trunk

    On the multilayer switch (Multilayer Switch1):

        Enable IP routing (ip routing)

        Create SVIs for VLAN 30 and VLAN 40 with IP addresses

        Configure trunk port to Switch2

        (Optional) Configure DHCP relay or act as DHCP server

    DHCP server (DHCPSRV): can be a dedicated server or a laptop with DHCP service enabled, providing IPs to all VLANs (via DHCP relay on the multilayer switch).

## ✨ Features

    ✅ 1 multilayer switch – inter‑VLAN routing via SVIs

    ✅ 1 Layer 2 switch – VLAN access ports and trunking

    ✅ Two VLANs (30, 40) – logical network segmentation

    ✅ Multiple end devices – laptops and PC across both VLANs

    ✅ DHCP server – automatic IP assignment (can be extended to all VLANs)

    ✅ Trunking (802.1Q) – between switches

    ✅ Full Packet Tracer file (.pkt) – ready to load and practice

    ✅ Documentation – VLAN mapping, switch configs, SVI configuration, DHCP setup

## 🛠️ Built With

    Cisco Packet Tracer – version 8.x

    CLI – switch configuration (VLANs, trunking, SVIs)

## 🤝 Contributing

### Contributions are welcome! To extend this lab:

    Fork the repository.

    Add more VLANs (e.g., VLAN 50 for management).

    Implement VTP (VLAN Trunking Protocol) for centralised VLAN management.

    Add a router (external) for additional WAN connectivity.

    Configure port security and DHCP snooping.

    Open a pull request with a clear description.

## 📜 License

Distributed under the MIT License. See the LICENSE file for more information.
Free to use, modify, and share for educational purposes.
