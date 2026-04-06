# Enterprise Network Lab — Inter-VLAN, NAT & ISP Connectivity

##  Overview
Designed and troubleshot an enterprise-style network in a dedicated lab environment with ISP connectivity simulation.

##   Topology
![Topology](topology.png)# Enterprise Network Lab — Inter-VLAN, NAT & ISP Connectivity

## 🔹 Overview
Designed and troubleshot an enterprise-style network in a dedicated lab environment with ISP connectivity simulation.

## 🔹 Topology
[Topology](topology.png)<img width="959" height="819" alt="image" src="https://github.com/user-attachments/assets/92a74124-c074-4c29-a1f6-94db092597ad" />


## 🔹 Network Design
- VLAN 100 → 172.16.0.0/24
- VLAN 200 → 172.17.0.0/24
- WAN Link → 172.18.0.0/30
- NAT configured for internet access

## 🔹 Key Configurations
- Inter-VLAN Routing using L3 Switch (SVIs)
- PAT (NAT overload) on Edge Router
- Trunk & Access Port configuration

## 🔹 Verification
![Verification](verification.png)

- Successful communication between VLANs
- Internet access via NAT verified
- End-to-end connectivity tested using ping & traceroute

## 🔹 Learning Outcome
- Understood packet flow across VLANs and WAN
- Gained hands-on troubleshooting experience

##  Network Design
- VLAN 100 → 172.16.0.0/24
- VLAN 200 → 172.17.0.0/24
- WAN Link → 172.18.0.0/30
- NAT configured for internet access

##  Key Configurations
- Inter-VLAN Routing using L3 Switch (SVIs)
- PAT (NAT overload) on Edge Router
- Trunk & Access Port configuration

##   Verification
![Verification](verification.png) <img width="1367" height="746" alt="image" src="https://github.com/user-attachments/assets/a6ecba10-cb97-44d4-8b35-1be670efe29b" />


- Successful communication between VLANs
- Internet access via NAT verified
- End-to-end connectivity tested using ping & traceroute

## 🔹 Learning Outcome
- Understood packet flow across VLANs and WAN
- Gained hands-on troubleshooting experience
