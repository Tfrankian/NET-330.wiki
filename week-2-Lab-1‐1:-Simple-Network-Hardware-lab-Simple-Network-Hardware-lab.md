- once u open putty do the following 

System Configuration Dialog 
Would you like to enter the initial configuration dialog? [yes/no]: n
Would you like to terminate autoinstall? [yes]: y

- enable
- conf t
- Foster: fastethernet 0/1
192.168.3.1/24 
- Skiff: fastethernet 0/1
192.168.1.1/24

### Kali 

- sudo ip addr add 192.168.3.2/24 dev eth 0






### issues
- forgot to put in default gateway
- ethernet cord wasn't fully plugged in
### sources
- https://community.spiceworks.com/t/configuring-a-cisco-1841-router-from-scratch/1009364