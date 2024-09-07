On a Cisco Router, simply type exit until you get to the proper layer

There are 3 layers:
1. No text in ()
2. (Config)
3. (Config-if*) (this is config for a set of ports

To set muliple Ports to a VLAN:
1. (interface range FastEthernet 0/x-y (x and y being the port ranges you want to set)
2. switchport access vlan x (x being the clan you want to switch. You can also set all trunk ports with switchport trunk vlan 1)

