**# Enterprise Network Simulation: Router-on-a-Stick Project**



This project demonstrates a VLAN-based network with a router-on-a-stick configuration, DHCP, and ACLs, built using Cisco Packet Tracer. It has been designed for portfolio purposes with the intention of showcasing Layer 2 and Layer 3 networking skills.







**## Project Overview**



The network consists of:

\- One router (G0/0/0) performing router-on-a-stick

\- One switch (Fa0/24) with three VLANs:

&nbsp;	1. Admin (VLAN 10)

&nbsp;	2. IT (VLAN 20)

&nbsp;	3. Sales (VLAN 30)

\- Six PCs, two per VLAN

\- Trunk link between router and switch

\- DHCP configuration for dynamic IP assignment

\- ACL restricting Sales VLAN from accessing Admin VLAN







**## Network Topology**



Below is the visual representation of the network:



!\[Network Topology](images/topology.png)







**## VLAN Configuration**



| **VLAN ID** | **NAME**  | **PORTS ASSIGNED** |

|---------|-------|----------------|

| 10      | Admin | Fa0/1, Fa0/2   |

| 20      | IT    | Fa0/3, Fa0/4   |

| 30      | Sales | Fa0/5, Fa0/6   |







**## IP Addressing**



| **Device** | **Interface** | **IP Address**      | **Subnet Mask**    | **Gateway**       |

|--------|-----------|-----------------|----------------|---------------|

| PC0    | Fa0       | 192.168.10.2    | 255.255.255.0  | 192.168.10.1  |

| PC1    | Fa0       | 192.168.10.3    | 255.255.255.0  | 192.168.10.1  |

| PC2    | Fa0       | 192.168.20.2    | 255.255.255.0  | 192.168.20.1  |

| PC3    | Fa0       | 192.168.20.3    | 255.255.255.0  | 192.168.20.1  |

| PC4    | Fa0       | 192.168.30.2    | 255.255.255.0  | 192.168.30.1  |

| PC5    | Fa0       | 192.168.30.3    | 255.255.255.0  | 192.168.30.1  |



The above IP addresses have been assigned dynamically as DHCP was used.







**## DHCP Configuration**



Three DHCP pools were configured on the router:



* **Admin VLAN:**

	ip dhcp pool Admin

&nbsp;	network 192.168.10.0 255.255.255.0

&nbsp;	default-router 192.168.10.1

&nbsp;	dns-server 8.8.8.8



* **IT VLAN:**

	ip dhcp pool IT

 	network 192.168.20.0 255.255.255.0

 	default-router 192.168.20.1

 	dns-server 8.8.8.8

* **Sales VLAN:**

	ip dhcp pool Sales

 	network 192.168.30.0 255.255.255.0

 	default-router 192.168.30.1

 	dns-server 8.8.8.8



Excluded router IPs:

&nbsp;	ip dhcp excluded-address 192.168.10.1

 	ip dhcp excluded-address 192.168.20.1

 	ip dhcp excluded-address 192.168.30.1



--> PCs can now obtain IP addresses automatically based on VLAN.







**## ACL Configuration**



An extended ACL was configured to restrict access between VLANs.

The objective of the ACL is to block traffic originating from the sales VLAN (192.168.30.0/24) from accessing the Admin VLAN (192.168.10.0/24), while allowing all other traffic.



&nbsp;	access-list 10 deny 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255

&nbsp;	access-list 10 permit any

&nbsp;	interface g0/0/0.10

&nbsp;	ip access-group 10 in



This ACL is applied inbound on the Admin VLAN sub-interface to ensure traffic from the Sales VLAN is filtered before reaching the Admin network.







**## Connectivity Tests**



* PC0 -> Gateway (192.168.10.1) ✅
* PC2 -> Gateway (192.168.20.1) ✅
* PC4 -> Gateway (192.168.30.1) ✅
* PC0 <-> PC1 (Admin VLAN) ✅
* PC2 <-> PC3 (IT VLAN) ✅
* PC4 <-> PC5 (Sales VLAN) ✅
* PC4 -> PC0 (Sales -> Admin) ❌ **blocked  by ACL**







**## Reference Images**



* Topology: !\[Network Topology](images/topology.png)
* VLANs: !\[VLAN](images/show\_vlan\_brief.png)
* Trunk: !\[Trunk](images/show\_interfaces\_trunk.png)
* Router Interfaces: !\[Router Int](images/show\_ip\_interface\_brief.png)
* DHCP Test: !\[DHCP](images/pc\_dhcp.png)
* ACL Test: !\[ACL LIST](images/show\_access\_lists.png)







**## Summary \& Learning Points**



* Implemented VLANs to segment network logically
* Configured Router-on-a-Stick for inter-VLAN routing
* Set up DHCP for dynamic IP assignment
* Applied ACL to control access between VLANs
* Learned real-world network configuration principles using Cisco Packet Tracer.







**## Challenges \& Notes**



* Packet Tracer ICMP sometimes bypasses ACLs. Real devices would enforce ACLs correctly.
* Learned the importance of applying ACLs inbound on the correct sub-interface.
* DHCP made the network automated and modern.
