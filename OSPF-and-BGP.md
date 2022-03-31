### Useful commands for OSPF configuration
--------
To create an OSPF instance on a router:
`router ospf 1`   

After running the above command you must define all of the directly connected networks to advertise on Area 0:

`network network_address wildcard_mask area 0`

To check routes:

`sh ip route`



