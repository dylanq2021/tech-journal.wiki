## Setting DHCP Pools
1. Place a generic server in Packet Tracer
2. Go to **Services** tab and enable DHCP
3. Change the Start Address of serverPool to 100 in the last octet
4. Create a pool for each VLAN
   * Default gateway is the router address for the VLAN
   * Leave DNS as 0.0.0.0
   * Set the Start IP address (multiples of 10)
   * Make sure subnet mask is correct
   * Set max users 
5. Setup DHCP broadcast from user VLANs to the DHCP server
   * On a router enter configure terminal, interface vlan x
   * ip helper-address DHCP-IP
   * Repeat for each vlan on the network