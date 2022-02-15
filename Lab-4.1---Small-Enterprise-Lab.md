### Overview and Reflection
------
In this lab we were tasked with creating a small enterprise in Packet Tracer. We had to start from scratch and build a network with 5 different subnets as well as DHCP and DNS. We had to plan out the network information for each subnet. The table below is the final iteration of my network. 

|subnet|address|subnet mask|vlan ID|Host Ranges|Default Gateway|Ranges|
|---|---|---|---|---|---|---|  
|MGMT|10.0.7.0|/24|1|10.7.7.1-10.7.7.254|10.7.7.1|10.7.7.10-10.7.7.250|
|clinic|10.7.0.0|/23|10|10.7.0.1-10.7.1.254|10.7.0.1|10.7.0.10-10.7.1.250|
|visitor|10.7.20|/23|20|10.7.2.1-10.7.3.254|10.7.2.1|10.7.2.10-10.7.3.250|
|office|10.7.4.0|/23|30|10.7.4.1-10.7.5.254|10.7.4.1|10.7.4.10-10.7.5.250|
|counseling|10.7.6.0|/24|40|10.7.4.10-10.7.5.250|10.7.6.1|10.7.6.10-10.7.6.250|


The only problem that I ran into is my Clinic subnet is not getting distributed IP addresses by the DHCP server. As of writing I am unable to figure out why this is. I have checked my DHCP server and the clinic pool has all of the correct network information. I have made sure that all of the switches have the correct Vlans on the ports connecting them.  I have a suspicion that it has to do something on the command line in the switches instead of a physical problem, however I am not sure. I am not sure because even in the command line I have done the same thing for the clinic subnet as I have with all of the other subnets. I will update this page when the issue is solved. 