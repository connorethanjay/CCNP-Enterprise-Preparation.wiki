# 1.10.b - OSPF Neighbor relationship and authentication

For an OSPF neighbor adjacency to form, the following must match:

* The OSPF area must match between the two routers.
* The form of authentication if configured must match.
* The network subnets must match.
* The Hello / Dead timers must match on both routers.
* The stub flags eg. Stub area, Totally stubby areas, Not so stubby areas, etc must match between the two routers.
* The MTU (Maximum transmission unit) must match between the two routers. 
  * If the MTUs are mismatched and you input the show ip ospf neighbors command, you will see the EXSTART/EXCHANGE state.