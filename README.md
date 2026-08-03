# Routing and Switching Project — VLANs & Inter-VLAN Routing

Cisco Packet Tracer lab demonstrating VLAN segmentation and inter-VLAN routing across a multi-router, multi-switch topology.

📄 File: `routing_and_switching_project.pkt`
🛠 Built with: Cisco Packet Tracer *(fill in version, e.g. 8.2.2)*

---

## 📖 Overview

This project simulates a small enterprise network divided into multiple VLANs for traffic segmentation, with routing configured to allow controlled communication between VLANs. It demonstrates core switching and routing concepts used in real-world network design and is aligned with CCNA-level topics.

**Topology at a glance:**
- Routers: *4+ (fill in exact count and roles, e.g. R1–R4)*
- Switches: *4+ (fill in exact count, e.g. multilayer / access switches)*
- End devices: *(fill in, e.g. PCs, servers, laptops per VLAN)*
- Inter-VLAN routing method: *Router-on-a-Stick / Multilayer Switch (SVI) — specify which*

---

## 🗺️ Network Topology

```
[ Add a topology diagram or screenshot here, e.g. topology.png ]

Example structure:
        Internet/WAN
             |
           [R1]
             |
        Trunk Link
             |
          [SW1] --- [SW2] --- [SW3] --- [SW4]
           /  \        \          \
       VLAN10 VLAN20  VLAN30    VLAN40
        (PCs)  (PCs)   (Servers)  (Mgmt)
```

*(Replace with the actual layout from your `.pkt` file — router/switch names, links, and connected end devices.)*

---

## 🔢 VLAN & IP Addressing Scheme

| VLAN ID | VLAN Name       | Subnet            | Gateway (SVI/Sub-int) | Purpose            |
|---------|-----------------|--------------------|-------------------------|---------------------|
| 10      | *e.g. Sales*    | *192.168.10.0/24*  | *192.168.10.1*          | *End-user devices*  |
| 20      | *e.g. IT*       | *192.168.20.0/24*  | *192.168.20.1*          | *End-user devices*  |
| 30      | *e.g. Servers*  | *192.168.30.0/24*  | *192.168.30.1*          | *Server farm*       |
| 40      | *e.g. Mgmt*     | *192.168.40.0/24*  | *192.168.40.1*          | *Network mgmt*      |

*(Fill in with your actual VLAN IDs, names, subnets, and gateway addresses.)*

### Router / Interconnect Addressing

| Device | Interface | IP Address | Description |
|--------|-----------|------------|--------------|
| R1     | Gig0/0.10 | 192.168.10.1/24 | VLAN 10 sub-interface |
| R1     | Gig0/0.20 | 192.168.20.1/24 | VLAN 20 sub-interface |
| R1–R2  | Serial/Gig link | *fill in* | Router-to-router link |

---

## ⚙️ Key Configurations

### 1. VLAN Creation (on switches)
```
enable
configure terminal
vlan 10
 name SALES
vlan 20
 name IT
exit
```

### 2. Trunk Ports (switch-to-switch / switch-to-router)
```
interface range gig0/1 - 2
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40
```

### 3. Access Ports (switch-to-PC)
```
interface fa0/1
 switchport mode access
 switchport access vlan 10
```

### 4. Inter-VLAN Routing — Router-on-a-Stick (example)
```
interface gig0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0

interface gig0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
```

*(Or, if using multilayer switches with SVIs, document `interface vlan X` + `ip routing` config instead.)*

### 5. Routing Between Routers
```
router ospf 1
 network 192.168.0.0 0.0.255.255 area 0
```
*(Replace with your actual routing protocol — static, RIP, EIGRP, or OSPF — and configuration.)*

---

## ✅ Verification Commands

```
show vlan brief
show interfaces trunk
show ip interface brief
show ip route
ping <destination>
```

Use these on the relevant devices in Packet Tracer to confirm VLANs are correctly assigned, trunks are up, routing tables are populated, and end-to-end connectivity works between VLANs.

---

## 🎯 Learning Objectives

- Configure and verify VLANs on Cisco switches
- Configure trunk and access ports
- Implement inter-VLAN routing (router-on-a-stick or SVI/multilayer switching)
- Configure routing between multiple routers to enable full network reachability
- Verify connectivity and troubleshoot Layer 2/Layer 3 issues using `show` and `ping`/`traceroute` commands

---

## ▶️ How to Open This Project

1. Install [Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer) (free with a Cisco NetAcad account).
2. Clone or download this repository.
3. Open `routing_and_switching_project.pkt` in Packet Tracer.
4. Use the Simulation mode to trace packets between VLANs, or click into each device's CLI to review configurations.

---

## 📂 Repository Structure

```
.
├── routing_and_switching_project.pkt   # Main Packet Tracer file
└── README.md                            # This file
```

---

## 👤 Author

*Your name / GitHub handle*

## 📝 License

*(Add a license if you want others to reuse this, e.g. MIT)*
