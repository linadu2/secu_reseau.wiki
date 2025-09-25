# Config de base de `ROGUE-01`
```
conf t
hostname ROGUE-01
ip domain-name formation.lab

int f0/0
 ip add 10.1.0.253 255.255.255.0
 no shut
 exit

ip route 0.0.0.0 0.0.0.0 10.1.0.254

ip dhcp pool CLIENT_LAN
 network 10.1.0.0. 255.255.255.0
 dns-server 1.1.1.1
 default-router 10.1.0.254
 exit

end
write memory
```