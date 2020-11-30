# Dell switch commands

Enter privileged mode: `enable`
Enter configuration mode: `configure`
Exit from modes: Ctrl-Z
Make changes permanent: 
- `copy running-config startup-config`

  (This is also necessary after editing the configuration in the web interface)
- `write`? (equivalent?)
- `show running-config`
- `show startup-config`

Upstream port getting disabled? Disable spanning tree on the switch.

## Configuration Mode

- `interface out-of-band`
    - `ip address X.Y.Z.A N.N.N.N`

# Running a TFTP server

- Install `atftpd`.
- Make sure `/srv/tftp` is owned by `nobody`. (may also use any other directory)
- `cd /srv/tftp`
- `atftpd --daemon --no-fork -v $(pwd)`

# Working configuration

```
!Current Configuration:
!Software Capability "Stack Limit = 12, VLAN Limit = 4093"
!Image File "N4000v6.5.4.15"
!System Description "Dell Networking N4032F, 6.5.4.15, Linux 3.7.10-77c011e4"
!System Software Version 6.5.4.15
!Cut-through mode is configured as disabled
!
configure
slot 1/0 3    ! Dell Networking N4032F
stack
member 1 2    ! N4032F
exit
interface out-of-band
ip address 192.168.238.2 255.255.255.0 0.0.0.0
exit
ip http secure-server
interface vlan 1
ip address dhcp
exit
! username "admin" password <REDACTED> privilege 15 encrypted
ip ssh server
no spanning-tree
application install SupportAssist auto-restart start-on-boot
!
interface Te1/0/1
speed 1000
description "Upstream"
spanning-tree disable
switchport mode trunk
exit
snmp-server engineid local 800002a203f8b156424998
exit
```
