#  Commands to configure PAT

- `enable`
- `configure terminal`
- `interface fastethernet 0/0`
- `ip nat inside`
- `interface serial 0/0/0`
- `ip nat outside`
- `exit`
- `ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0`
- `access-list 1 permit 192.168.0.0 0.0.0.255`
- `ip nat inside source list 1 pool test overload`
- `end`
- `copy run start`