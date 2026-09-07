## Commands to navigate different modes on a Cisco Switch/Router

- `enable` — enters Privileged EXEC mode
- `configure terminal` — enters Global Configuration mode
- `interface FastEthernet0/1` — enters Interface Configuration mode
- `vlan 100` — enters VLAN Configuration mode
- `end` — returns to Privileged EXEC from anywhere in config mode
- `write memory` — saves the running config (run from Privileged EXEC)

## Commands to create VLANs on switch

- `vlan 100` — creates the VLAN
- `name FacStaff` — names the VLAN
- `show vlan brief` — verifies VLANs and port membership

## Setting access and trunk ports on switch

- `switchport mode access` — sets port to access mode
- `switchport access vlan 100` — assigns port to a VLAN
- `switchport trunk encapsulation dot1q` — sets trunk encapsulation
- `switchport mode trunk` — sets port to trunk mode
- `switchport trunk allowed vlan 100,110` — restricts VLANs allowed on trunk
- `show interfaces trunk` — verifies trunk status

## Configure interfaces in "ranges"

- `interface range FastEthernet0/4-12` — selects multiple ports at once
- `switchport mode access` — applies to all ports in range
- `switchport access vlan 100` — applies to all ports in range
