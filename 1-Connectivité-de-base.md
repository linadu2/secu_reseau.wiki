## 🔧 Configuration Initiale du Réseau

### Topologie

- **RT-01** : Routeur (10.1.0.254/24)
- **SW-01** : Switch (10.1.0.241/24)
- **IT-01** : Machine IT (10.1.0.1/24)
- **RED-01** : Machine Attaquante (10.1.0.100/24)

### Configuration de Base

**📌 RT-01 (Routeur)**

```cisco
en
conf t
hostname RT-01
ip domain-name formation.lab

line console 0
 logging synchronous
 exit

int f0/1
 description WAN
 ip add dhcp
 ip nat outside
 no shut
 exit

int f0/0
 description LAN
 ip add 10.1.0.254 255.255.255.0
 ip nat inside
 no shut
 exit

ip access-list standard ACL_NAT
 permit 10.1.0.0 0.0.0.255
 exit

ip nat inside source list ACL_NAT interface f0/1 overload

end
write memory
```

**📌 SW-01 (Switch)**

```cisco
en
conf t
hostname SW-01
ip domain-name formation.lab

line console 0
 logging synchronous
 exit


no ip routing -> si vous utilisez un switch L3 /!\

int vlan 1
 ip address 10.1.0.241 255.255.255.0
 no shut
 exit

ip default-gateway 10.1.0.254

end
write memory
```

**📌 IT-01 (Machine Victime)**

```bash
auto eth0
iface eth0 inet static
    address 10.1.0.1
    netmask 255.255.255.0
    gateway 10.1.0.254
    up echo nameserver 1.1.1.1 >> /etc/resolv.conf
```

**📌 RED-01 (Machine Attaquante)**

```bash
auto eth0
iface eth0 inet static
    address 10.1.0.100
    netmask 255.255.255.0
    gateway 10.1.0.254
    up echo nameserver 1.1.1.1 >> /etc/resolv.conf
```

---
