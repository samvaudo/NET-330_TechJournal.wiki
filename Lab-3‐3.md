DHCP in packet tracer

Set up a DHCP enabled server system, with connection to all supported devices.

Set each Default Gateway, Start & End IP addresses, and network for a given VLAN

Tip: Create a network table to speed up this process.

For the VLAN Switches: set each supported VLAN with ip helper-address <address> <mask> from the CLI 

ServerPool:

Typically, serverPool is a default DHCP pool that can't be removed. Edit this server pool to match the management network that is used, as this is the safest use for serverPool.

