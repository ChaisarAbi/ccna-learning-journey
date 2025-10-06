# Lab 01 - Basic Router Connectivity
<img width="459" height="269" alt="image" src="https://github.com/user-attachments/assets/fa2a17b2-f3af-4e7b-8eb1-ce37da727efc" />

## 🎯 Objective
Connect two PCs in different networks via a router and enable communication.

## 🗺️ Topology
PC1 (192.168.10.10/24) ←→ Router (192.168.10.1/24, 192.168.20.1/24) ←→ PC2 (192.168.20.10/24)

## ⚙️ Commands
Router> enable
Router# conf t
Router(config)# int g0/0
Router(config-if)# ip address 192.168.10.1 255.255.255.0
Router(config-if)# no shut
Router(config)# int g0/1
Router(config-if)# ip address 192.168.20.1 255.255.255.0
Router(config-if)# no shut


## 🧩 What I Learned
- How to configure router interfaces
- How to assign IP and gateways to PCs
- Basic inter-network communication (Layer 3 routing)
