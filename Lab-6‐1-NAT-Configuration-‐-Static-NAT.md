# Lab 6-1: Static NAT

## Setting NAT interfaces
- `enable`
- `configure terminal`
- `interface fastethernet 0/0`
- `ip nat inside`
- `interface serial 0/0/0`
- `ip nat outside`

## Commands for static NAT (with example)
- `ip nat inside source static 10.0.0.2 50.0.0.1`
- Example: web server 10.0.0.2 (inside local) is reached from outside as 50.0.0.1 (inside global)

## Routing that made it work
- R1: `ip route 30.0.0.0 255.0.0.0 20.0.0.1`
- R0: `ip route 50.0.0.0 255.0.0.0 20.0.0.2` (route to the public NAT address, not 10.0.0.0)
- `clock rate 64000` on the DCE end of the serial link