### Useful Cisco Commands and Actions
------
`configure` - Configure mode to be able to make configurations to the router. 

`(config)interface range FastEthernet 0/x-y` - This allows you to configure multiple ports at once

`(config-if-range)switchport access vlan x` - Defines the vlan for all ports in the range

`(config)ip routing` - Turns on routing

`(config)interface vlan 100` - Allows you to configure vlan interfaces

`(config-if)ip address 10.25.100.1 255.255.255.0` - This would set the above IP address to vlan 100

To add a vlan to the database on a switch or router click on the switch or router and navigate to the config menu. From there navigate to "VLAN Database" and then add the VLAN name and number. 