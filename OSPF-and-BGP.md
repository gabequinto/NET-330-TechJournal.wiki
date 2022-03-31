### Useful commands for OSPF configuration
--------
To create an OSPF instance on a router:  
`router ospf 1`   

After running the above command you must define all of the directly  
connected networks to advertise on Area 0:

`network network_address wildcard_mask area 0`  

To check routes:  

`sh ip route`  

while in config mode:  

`do sh ip route`  

### Useful commands for BGP configuration  
-------
To define the routers bgp instance and enter configuration:  

`router bgp AS_NUM`

To identify peers (interfaces of connected routers)  
`neighbor IP_OF_PEER remote-as PEER_AS`  

To advertise networks within AS you are working in:  
`network NETWORK_ADDRESS mask SUBNET_MASK_OF_NETWORK`   

To check the BGP config:  
`do show run`



