config SW-01
```
ena
conf t
ip dhcp snooping
no ip dhcp snooping information option
ip dhcp snooping vlan 1
interface G3/3
  ip dhcp snooping trust
  ip dhcp snooping limit rate 100
  exit

ip arp inspection vlan 1
interface G3/3
  ip arp inspection trust
  exit

arp access-list VL1-MAC-ALLOWED
  permit ip host 10.10.1.100 mac host 02a8.7775.e023 # à changer par votre MAC dans ce format
  exit
ip arp inspection filter VL1-MAC-ALLOWED vlan 1

exit
write memory
```
