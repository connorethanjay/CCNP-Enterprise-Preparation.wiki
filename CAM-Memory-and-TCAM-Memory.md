# CAM Memory

CAM (Content Addressable Memory) is a type of memory used by Cisco Switches which differs from traditional RAM.

* Traditional RAM uses a memory address to retrieve data stored at said memory address.
* CAM in comparison returns the memory address from where the data is stored.
# The CAM Table
* A CAM Table can only provide results as True (0) or False (1). 
  * This makes it most useful for building tables that rely on exact matches, such as MAC Address tables. 
* The CAM table is the primary table for Layer 2 forwarding decisions, since the Switch must find an exact match for the destination MAC address, or it will flood the packet out all ports in the specified VLAN.
* A CAM table is built by recording the source address & inbound port of all frames. As frames arrive on switch ports, the source MAC addresses are learned and recorded into the CAM table.
* In addition to this, the port of arrival and the VLAN are also recorded alongside a timestamp.
  * If a learned MAC Address moves to another port, the address and timestamp are rerecorded for the most recent arrival port, and the previous entry is deleted.
  * If a learned MAC Address is already present in the correct port on the table and new traffic is received, only it's timestamp is updated.

***
To view the contents of the CAM table, you can use the command "show mac address-table". In this example I searched for dynamically learned MAC Addresses.
<img src="https://github.com/user-attachments/assets/2d654e59-728f-4ea9-8810-58f3f865cefa" width="500px">
