## Finding your VLAN subnets and gateways
- `enable` 
- `show ip route` 
- `show ip interface brief` 

## How to create pools
- DHCP server > Services > DHCP > Service **On** 
- Pool Name / Default Gateway / Start IP / Subnet Mask / Max Users 
- **Add** 

## Working with serverPool
- Select the serverPool row, edit, then click **Save** (not Add) 
- serverPool can't be removed 

## Assigning ip helper addresses
- `configure terminal` 
- `interface vlan 100` 
- `ip helper-address 10.9.14.2` 
- (repeat for vlan 110, 130, 140)
- `end` 
- `write memory` 

## Setting clients to DHCP
- PC > config > **DHCP** 

## Verify
- `ping 10.9.16.136` (Lab1-01, other building) 
- `ping 10.9.14.2` (DHCP server) 