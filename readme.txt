Objective

Create multiple VLANs on a switch.

VLAN Table
VLAN	Name
10	USERS
20	SERVERS
Procedure
Step 1

Create VLANs.

enable

configure terminal

vlan 10

name USERS

vlan 20

name SERVERS
Step 2

Assign switch ports.

interface fa0/1

switchport mode access

switchport access vlan 10

Repeat for other ports.

Verification
show vlan brief

Expected Result

Ports appear under the correct VLAN.

Learning Outcome
VLAN Creation
Network Segmentation
Broadcast Domains