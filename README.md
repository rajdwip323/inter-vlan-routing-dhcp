# Corporate Office Network Infrastructure Design

A robust, enterprise-grade Layer 2/3 network segmentation and Inter-VLAN routing implementation designed and simulated in **Cisco Packet Tracer**.

---

## 📌 Project Overview
Modern corporate environments require secure and scalable network architectures. This project demonstrates logical network segmentation for a medium-sized office using three departments: **IT, HR, and Finance**. 

By segregating departments into dedicated **VLANs**, we limit the broadcast domains and secure department-specific data, while utilizing **Router-on-a-Stick (RoaS)** for controlled Inter-VLAN routing. Dynamic IP allocation is automated via local **DHCP pools** on the core router.

---

## 🛠️ Network Architecture & Subnetting Plan

| Department | VLAN ID | Subnet Range | Subnet Mask | Default Gateway |
| :--- | :---: | :--- | :--- | :--- |
| **IT** | VLAN 10 | `192.168.10.0/24` | `255.255.255.0` | `192.168.10.1` |
| **HR** | VLAN 20 | `192.168.20.0/24` | `255.255.255.0` | `192.168.20.1` |
| **Finance** | VLAN 30 | `192.168.30.0/24` | `255.255.255.0` | `192.168.30.1` |

---

## 💻 Configuration Scripts

### 1. Switch Configuration (VLANs, Access Ports & Trunking)
```text
enable
configure terminal

! Create VLANs
vlan 10
 name IT
vlan 20
 name HR
vlan 30
 name Finance
exit

! Assign Access Ports
interface FastEthernet 0/1
 switchport mode access
 switchport access vlan 10
exit

interface FastEthernet 0/2
 switchport mode access
 switchport access vlan 20
exit

interface FastEthernet 0/3
 switchport mode access
 switchport access vlan 30
exit

! Configure Trunk Interface to Router
interface GigabitEthernet 0/1
 switchport mode trunk
exit
