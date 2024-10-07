# Lab 6-1

Deliverable:

![Screenshot 2024-09-30 143714](https://github.com/user-attachments/assets/8f56b84a-8b22-4258-86c6-0b89c340fdf3)

Set a NAT Interface on the border router by:
*     interface <inside interface name>
*     ip nat inside
Do the same for the outside interface
*     interface <outside interface name>
*     ip nat outside
Then set the static NAT rule by
*     ip nat inside source static <inside address> <outside address>

# Lab 6-2

Deliverable:

![lab 6-2](https://github.com/user-attachments/assets/29353f74-6180-480d-9e9e-ac9cbe15ce89)

To configure PAT:

Set the NAT Interface Inside and Outside as above.

Create an Address pool:
*     ip nat pool <pool name> <public IP 1> <public IP 2 netmask <mask>
Create access-list to define internal IP
*     access-list 1 permit <inside network> <reverse mask of inside>
Assign pool and access-list to merge into a nat statement
*     ip nat inside source list 1 pool <pool name> overload
To check, enter the following into the Router# terminal:
*     show ip nat translations

# Lab 6-3

Deliverable:

[Packet Tracer LInk](https://github.com/samvaudo/NET-330_TechJournal/blob/main/NET-330%20NAT%20Lab%20-%20Sam%20Vaudo.pkt)

For PAT, you have to access-list ALL of the private networks for multiple networks.
