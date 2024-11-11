Deliverable 1:

![d1](https://github.com/user-attachments/assets/611e8aa6-1e59-41a9-b365-747bc374161d)

Step 3 is showing incorrect, however, the pings are correct for this assignment

![d1proof](https://github.com/user-attachments/assets/eb53f409-bc20-460c-b189-408bf832d47e)

Deliverable 2:

![d2](https://github.com/user-attachments/assets/00a1d463-281a-4517-8a91-b3d3f97c74f7)

How to configure standard ACL

1. `router(config)# ip access-list standard <list name>`
2. `router(config-acl-conf)# <deny/permit> <IP address or network> <wildcard mask/host>` (Do this as many rules as needed)
3. `router(config-acl-conf)# permit any`

To apply to a interface

1. `router(config)# interface <interface name>`
2. `router(config-if)# ip access-group <list name> <in/out>` 

How to configure extended ACL

1. `router(config)# ip access-list extended <list name>`
2. `router(config-acl-conf)# <deny/permit> <service> <IP address or network of source> <wildcard mask of source/host>` <IP address or network of destination> <wildcard mask of destination/host> eq <port (this is optional)> `(Do this as many rules as needed)
3. `router(config-acl-conf)# permit <service> any any`

To apply to a interface

1. `router(config)# interface <interface name>`
2. `router(config-if)# ip access-group <list name> <in/out>` 

Reflection:

The main issue came with step 3, as the configuration was a little confusing. In the end, the error occuring came down to whether or not I used the title `host` or the actual wildcard mask of the destination. 