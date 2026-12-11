## Step 1: Set interface IPs
- `en`
- `conf t`
- `hostname Pacific-ISP`
- `interface fa0/0`
- `ip address 192.168.1.2 255.255.255.252`
- `no shutdown`

## Step 2: Turn on BGP with your AS number
- `router bgp 2054`

## Step 3: Identify each neighbor and its AS
- `neighbor 192.168.1.1 remote-as 1010`
- `neighbor 192.168.3.2 remote-as 34908`
- `neighbor 192.168.4.2 remote-as 5132`

## Step 4: Advertise your own networks
- `network 192.168.3.0 mask 255.255.255.252`
- `network 192.168.4.0 mask 255.255.255.252`

## Step 5: Connect the internal network (BTV-Router only)
- `ip route 0.0.0.0 0.0.0.0 192.168.2.1`
- `router ospf 1`
- `default-information originate`
- `router bgp 3033`
- `redistribute ospf 1`

## Step 6: Save
- `end`
- `copy run start`

## Step 7: Verify
- `show ip bgp summary`
- `show ip route`
- `ping 172.16.6.2`