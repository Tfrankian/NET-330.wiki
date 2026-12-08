## Getting into the switch
- `no` (at the initial configuration dialog)
- `enable`
- `configure terminal` 

## Setting up the MLS (layer 3)
- `hostname West-MLS` 
- `ip routing` 
- `vlan 100` / `name West-Clinic` 
- `interface vlan 100` 
- `ip address 192.168.10.1 255.255.255.0` 
- `no shutdown` 

## Trunk and access ports
- `interface range gi1/0/1-2` 
- `switchport mode trunk` 
- `switchport mode access` 
- `switchport access vlan 50`

## Connecting the MLSs (backbone)
- `ip route 192.168.30.0 255.255.255.0 192.168.50.3` 

## Checking your work
- `show ip interface brief` 
- `show ip route` 
- `show vlan brief` 
- `ping 192.168.50.2` (MLS to MLS) 
- `ping 192.168.31.10` (West Clinic to East Admin) 

## Issues I ran into
- Two MLSs were 3560s, not 3650s 
- All MLS links stayed red — Fix: forgot to give them power 
- West Clinic couldn't ping East Admin (wing switches all in VLAN 1) — Fix: forgot to set some switches up