### Overview
------
This will be an article covering the NAT and PAT configurations that were covered in labs 6-1 and 6-2. 

### Lab 6-1 
------
This will be a generally short section that will include some of the important commands that were used in the lab. To define the inside and outside NAT on your interfaces first enter the interfaces with the command `interface fastEthernet x/x`. Than if you want to define the interface as the inside use the command `ip nat inside` and if you want to define it as the outside run the command `ip nat outside`. To set a static route run the command `ip nat inside source static <source ip> <destination address>`. 

### Lab 6-2
-------
To configure PAT you must define your inside and outside interfaces as in the Lab 6-1 section above. Next you must create a nat pool which defines the public IP address all of the internal systems will use. To do this run the command `ip nat pool <pool name> <public IP> <pubic IP> <netmask>`. Following this we will define which IP can use that pool. To do this run the command `access-list 1 permit <internal ips> <netmask>`. Following this, run the command `ip nat inside source list 1 pool <pool name> overload`. This will allow the translation of address from inside your network to the outside. 