Assignment in class: WEST2

Objective: Configure a WEST2 Router to integrate into the given the network configuration below:

Network Name | Network Address | Subnet Mask | Default Gateway | Router acting as Gateway
-- | -- | -- | -- | --
DataCenter-to WestRouter2 | 10.17.1.32 | 255.255.255.252 | 10.17.1.33 | Data Center-Router
West | 10.17.40.0 | 255.255.255.0 | 10.17.40.1 | West-Router

Materials:
* x1 Router
* x3 MLS
* x1 Unmanaged Switch
* x1 Bootable Kali
* x5 Ethernet Cable
* x1 Serial Cable





Commands on OSPF used:
* Configure hostname
    * enable
    * conf t
    * hostname "west2"
* Configure Interfaces
    * int fa0/0 (datacenter)
    * switchport mode access (not working atm)
    * ip address 10.17.1.34 255.255.255.252
    * no shut

    * int fa0/1 (West-Network)
    * switchport mode access (not working atm)
    * ip address 10.17.40.1 255.255.255.0
    * no shut

    * access
* Configure OSPF
   * enable
   * conf t
   * ip routing
   * router ospf 1
   * network 10.17.40.0 0.0.0.255 area 0
   * network 10.17.1.32 0.0.0.3 area 0
* save config
   * end
   * enable
   * copy run start


