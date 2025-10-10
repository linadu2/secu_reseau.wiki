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
exit
write memory

ip arp inspection vlan 1
interface G3/3
ip arp inspection trust
exit

exit
write memory
```
