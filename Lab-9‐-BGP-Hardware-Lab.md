Names: Aidan, Michael, Sam
Class: NET-330-01
Date: 10/28/24

# Group Lab #CL 9: BGP Hardware Lab (Group 3)

## Materials:
- Router (x1)
- Serial Cable (x1)
- Ethernet Cable (x2)

Network Name | Network Address | Subnet Mask
-- | -- | --
Vermont-ISP to Pacific-ISP | 192.168.1.1/30 | 255.255.255.252
Vermont-ISP to Burlington-BTV | 192.168.2.1/30 | 255.255.255.252

## Group 3 Router Configuration:
### Configure Hostname 
- Enable
- Conf t
- Hostname “Vermont-ISP”

### Configure Interfaces
- Int fa0/0 (to Burlington-BTV)
    - Ip address 192.168.2.1 255.255.255.252
    - No shut

- Int fa0/1 (to Pacific-ISP)
    - Ip address 192.168.1.1 255.255.255.252
    - No shut

### Configure Routing/BGP
- Router bgp 1010 (defines the AS for our router)

### Configure BGP Peers
- Conf t
- neighbor 192.168.1.2 remote-as 2054
- neighbor 192.168.2.2 remote-as 3033

### Configure BGP Advertise Networks
- Conf t
- Network 192.168.1.0 255.255.255.252 ( to Pacific)
- Network 192.168.2.0 255.255.255.252 (to Burlington)

Screenshots:

![Screenshot 2024-10-28 152032](https://github.com/user-attachments/assets/ea3185ee-01a0-434c-9ae6-4ad768818bef)

^^ Config of Vermont-ISP

Submission:
===
Deliverable 1:

![Screenshot 2024-10-28 152730](https://github.com/user-attachments/assets/b2d49298-cfff-45c0-95df-16d5f5190cb5)

**Figure 1:** Screenshot of the routing table on the Vermont-ISP router showing the BGP Routes successfully configured.

Deliverable 2:

Aidan - Took notes and organized information in a Tech Journal entry for reference.

Mike - Took notes and assisted with hardware setup and troubleshooting of BGP.

Sam - Configured router via CLI and verified connectivity to other group routers




