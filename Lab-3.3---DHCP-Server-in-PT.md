### Overview and Reflections
-------
For this lab we were tasked with configuring a DHCP server for a network in Packet Tracer. We already had the layout of the network to us, so we just had to worry about configuring the DHCP server and making sure all of our network got the correct assignments. I didn't run into to many problems with this lab, however it was hard to keep track of everything and if I could do it again I would probably be sure to keep track of everything I had done and do it in a systematic order. 

### Configuring DHCP Pools
------
To do this click on the services tab of the DHCP server and navigate to the DHCP tab. First you want to turn on the DHCP service before you do anything as it is a very easy step to forget or overlook. Following this you we can start creating the vlan pools. To start enter a name for the vlans, note that the serverPool vlan is a default that cannot be removed, but if you wish you can use it as a vlan. Next you will want to enter the default gateway for the pool. Make sure the default gateway is the router address for that vlan. Next if you have a DNS server you can enter that in the DNS field, however if you don't have one just leave it at 0.0.0.0. Following this you will put in the start IP address of your IP address range. It is useful to start at an address like .5 or .10 as it makes it easier to troubleshoot and keep track of IP addresses. Following this you must enter the subnet mask for the vlan that you are entering. After this it is as simple as entering in the max number of hosts which is determined by the subnet mask and leaving TFTP at 0.0.0.0. 

### IP Helper Address
--------
IP helper lets you assign the IP address of the DHCP server on the vlan interfaces within switches on the network. This is a crucial step and you will not be able to deliver DHCP services to the network without it. 