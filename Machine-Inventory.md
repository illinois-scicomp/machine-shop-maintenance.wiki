# Machine Inventory

## ACB (Advanced Computation Building)

**Protip if you go visit the ACB data center:** Spots 3 and 4 in
[parking lot B21](https://parking.web.illinois.edu/maps/campus-parking-map) are,
apparently, for use by data center visitors, free of charge.

- All our equipment is in ACB Pod 21 Rack 3.
- Public interfaces are connected to the `0017-engserv1-net` (`192.17.58.128/25`) network.
- Management interfaces are on the `0017-engilom-net` (`172.22.226.0/23`) network.

Here are some terrible cell phone pictures, current as of Oct 26, 2020 (click for larger view).

[<img alt="Front of ACB Pod 21 Rack 3" width="200" src="acb-rack-front.jpg">](acb-rack-front.jpg)
[<img alt="Back of ACB Pod 21 Rack 3" width="200" src="acb-rack-back.jpg">](acb-rack-back.jpg)

## Emergency Network Config

- 192.168.222.1 lager
- 192.168.222.2 porter
- 192.168.222.3 stout
- 192.168.222.4 dunkel
- 192.168.222.5 koelsch

## High Performance Rack-Mount Machines ("Beers")

### porter.cs.illinois.edu

-   P-Tag P10R63336
-   Location: ACB, Pod 21, Rack 3, RU 28-31
-   [2x Haswell-E 8-core Xeon](http://ark.intel.com/products/83356/Intel-Xeon-Processor-E5-2630-v3-20M-Cache-2_40-GHz)
-   64 GiB of DDR4 RAM
-   2x Nvidia Titan X
-   Switch ports:
    -   Main: `acbdc32/E4`
    -   Management: `acbdc32/E3`
-   MAC Addresses
    ```
    enp4s0f0: 0c:c4:7a:6b:69:c2 (1G, 192.17.58.215/25)
    enp4s0f1: 0c:c4:7a:6b:69:c3 (1G, 192.168.238.1/24, connected to OOB management port on Dell N4032F)
    Management MAC: 0c:c4:7a:6e:02:f1 (172.22.165.101)
    ens5: 80:61:5f:08:ad:30 (10G, connected to Dell N4032F)
    ```

### stout.cs.illinois.edu

-   P-Tag: P10R63337
-   Location: ACB, Pod 21 Rack 3, RU 23-26
-   [2x Haswell-E 8-core Xeon](http://ark.intel.com/products/83356/Intel-Xeon-Processor-E5-2630-v3-20M-Cache-2_40-GHz)
-   64 GiB of DDR4 RAM
-   AMD Fiji GPU
-   Switch ports:
    -   Main: `acbdc32/E6`
    -   Management: `acbdc32/E5`
-   MAC Addresses
    ```
    enp4s0f0: 0c:c4:7a:6b:69:ce (1G, 192.17.58.216/25)
    enp4s0f1: 0c:c4:7a:6b:69:cf (1G, unused)
    Management MAC: 0c:c4:7a:6e:02:f7 (172.22.165.102)
    ens1: 80:61:5f:08:ac:a1 (10G, connected to Dell N4032F)
    ```

### dunkel.cs.illinois.edu

-   P-Tag P10R63450
-   Location: ACB, Pod 21, Rack 3, RU 18-21
-   [2x Broadwell-EP 12-core Xeon](https://ark.intel.com/products/91767/Intel-Xeon-Processor-E5-2650-v4-30M-Cache-2_20-GHz)
-   256 GiB of 2133 DDR4 RAM
-   1x Nvidia Titan V
-   Switch ports:
    -   Main: `acbdc32/E7`
    -   Management: `acbdc32/E8`
-   MAC Addresses
    ```
    enp3s0f0: 34:97:f6:5b:1d:d5 (1G, 192.17.58.138/25)
    enp3s0f1: 34:97:f6:5b:1d:d6 (1G, unused)
    Management MAC: 34:97:f6:5b:1d:d7 (172.22.165.137/24)
    ens1: 80:61:5f:08:ac:cb (10G, connected to Dell N4032F)
    ```

### koelsch.cs.illinois.edu

-   P-Tag P10R63848
-   Location: ACB, Pod 21, Rack 3, RU 13-16
-   [2x Haswell-E 10-core Xeon](https://ark.intel.com/products/81705/Intel-Xeon-Processor-E5-2650-v3-25M-Cache-2_30-GHz)
-   256 GiB of 2133 DDR4 RAM
-   1x Nvidia K40c
-   Switch ports:
    -   Main: `acbdc32/E10`
    -   Management: `acbdc32/E9`
-   MAC Addresses:
    ```
    enp3s0f0: 0c:c4:7a:2b:08:40 (1G, 192.17.58.134/25)
    enp3s0f1: 0c:c4:7a:2b:08:41 (1G, unused)
    0c:c4:7a:29:b9:fa (172.22.226.67/23, koelsch-mgmt.cs)
    ens5: 80:61:5f:08:ac:bc (10G, connected to Dell N4032F)
    ```

**NOTE:** The rack rails on this machine *lock* when it's fully pulled out. To unlock them,
pull on the O-shaped holes within the rails.

![Stupid koelsch rack lock](koelsch-rack-lock.jpg)

### lager.cs.illinois.edu

-   P-Tag P10R43047
-   Location: ACB, Pod 21, Rack 3, RU 3-4
-   Dell PowerEdge R720
-   20 cores of Xeon 2680v2
-   128 GiB of 1866 DDR3 RAM
-   [Dell PERC H710p mini][h710p]
    -   2x 300 GB in RAID1, boils down to 300 GB OS disk
-   [Dell PERC H810 Raid Controller](https://www.dell.com/support/home/en-us/product-support/product/poweredge-rc-h810/drivers)
    - Connected to 2x PowerVault MD1200
    - RAID50 with 11 disks per span, one span per enclosure (two spans total),
      one hot spare per enclosure
    - Stride unit 64k (according to Dell iDRAC)
-   Switch ports:
    -   Main: plugged into Dell N4032F
    -   Previously used: `acbdc33/C7` (allocated, unused)
    -   Management Port: `acbdc33/C6`
-   MAC Addresses
    -   Management MAC `5c:f9:dd:fc:fc:b4`
    -   Other MAC Addresses
        ```
        eno1: b8:2a:72:cf:c5:6d
        eno2: b8:2a:72:cf:c5:6f
        eno3: b8:2a:72:cf:c5:71
        eno4: b8:2a:72:cf:c5:73
        ```
        (only `eno1` is currently configured for DHCP)
        - Numbers correspond to numbers on back

### bock.cs.illinois.edu

-   P-Tag P10R43064
-   Location: ACB, Pod 21, Rack 3, RU 5-6
-   Dell PowerEdge R720
-   20 cores of Xeon 2680v2
-   128 GiB of 1866 DDR3 RAM
-   2x Xeon Phi (not configured)
-   [Dell PERC H710p mini][h710p]
-   4x1TB in RAID5(?) -> 3TB visible to OS
-   Switch ports:
    -   Main: plugged into Dell N4032F
    -   Previously used: `acbdc33/C5` (allocated, unused)
    -   Management: `acbdc33/C4`
-   MAC Addresses
    -   Management MAC `5c:f9:dd:fe:70:76`
    -   Others
        ```
        eno1: b8:2a:72:d6:79:60
        eno2: b8:2a:72:d6:79:62
        eno3: b8:2a:72:d6:79:64
        eno4: b8:2a:72:d6:79:66
        ```
        (only `eno1` is currently configured for DHCP)
        - Numbers correspond to numbers on back

### tripel.cs.illinois.edu

-   P-Tag P10R43050
-   Location: ACB, Pod 21, Rack 3, RU 7-8
-   Dell PowerEdge R720
-   20 cores of Xeon 2680v2
-   128 GiB of 1866 DDR3 RAM
-   [Dell PERC H710p mini][h710p]
-   4x1TB in RAID5(?) -> 3TB visible to OS
-   2xNvidia GK110
-   Switch ports:
    -   Main: plugged into Dell N4032F
    -   Previously used: `acbdc33/C3` (allocated, unused)
    -   Management: `acbdc32/C8`
-   MAC Addresses
    -   Management MAC `5c:f9:dd:fc:fc:8c`
    -   Others:
        ```
        eno1: b8:2a:72:cf:a8:37
        eno2: b8:2a:72:cf:a8:39
        eno3: b8:2a:72:cf:a8:3b
        eno4: b8:2a:72:cf:a8:3d
        ```
        (only `eno1` is currently configured for DHCP)
        - Numbers correspond to numbers on back

[h710p]: https://www.dell.com/support/home/en-us/product-support/product/poweredge-rc-h710/docs

## Other Rack-Mount Equipment

2x [PowerVault MD1200](https://www.dell.com/support/home/en-us/product-support/product/powervault-md1200/overview) "Direct Attached Storage"
-   Location: ACB, Pod 21, Rack 3, RU 9-10, 11-12
-   P-Tag P10R43052
-   P-Tag P10R43051
-   Connected to the PERC H810 on lager
-   48 TB of disk in each

[Dell N4032F](https://www.dell.com/support/home/en-us/product-support/product/networking-n4000-series/docs) 10 Gb switch
-   Location: ACB, Pod 21, Rack 3, RU 33
-   MAC Addresses: (likely)
    - `f8:b1:56:42:49:9a`
    - `f8:b1:56:42:49:9b`
-   Upstream switch port: `acbdc33/C8`
-   P-Tag P10R43045
-   OOB management port is connected to porter's enp4s0f1 (may also use any other directory)
    -   `192.168.238.2/24` (`f8:b1:56:42:49:99`)
-   See [Dell switch commands](Dell-Switch-Commands)

[Dell MPU4032](https://www.dell.com/en-us/work/shop/dell-digital-kvm-switch-dmpu4032/apd/a7546775/networking) Digital KVM Switch
-   Location: ACB, Pod 21, Rack 3, RU 41
-   P-Tag P10R43044
-   LAN1: `00:e0:86:21:81:25` (`hops-1.cs.illinois.edu`) (connected)
    - Switch Port: `acbdc32/E11`
-   LAN2: `00:e0:86:21:81:26` (`hops-2.cs.illinois.edu`)
    - Switch Port: `acbdc32/E12`
-   Somewhat similar to a [Vertiv/Avocent MPU4032DAC](https://www.vertiv.com/en-us/products-catalog/monitoring-control-and-management/ip-kvm/avocent-mpu4032dac-digital-kvm-switch/)
-   The "SETUP" port in the manual is the one marked 10101. (Andreas has an adapter that seems to work.)
-   Don't try to download firmware from Vertiv. Instead start at <http://www.dellkvm.com/>:
    -   [Firmware downloads](https://www.vertiv.com/en-us/support/software-download/it-management/avocent-switches-for-dell-software-downloads/)
-   The terminal viewers are broken when used via SSH port forwards, use `sshuttle`
    -   Become `root`
    -   Set `SSH_AUTH_SOCK` to the same thing as in your user session
    -   `sshuttle -v -r andreask_work@porter.cs.illinois.edu 0/0 -x porter.cs.illinois.edu`


[Dell KMMLED185](https://www.dell.com/en-uk/shop/dell-185in-led-kmm-dkmmled185-001-international-english-keyboard/apd/a7485906/networking) Keyboard/mouse/screen in rack
-   P-Tag P10R43048
-   Location: ACB, Pod 21, Rack 3, RU 34
-   There are two power plugs, only one is needed (which one? good luck)
-   The little black USB is keyboard/mouse
-   The blue USBs are pass-through from the front panel
-   You can press the power symbol to turn on (shows blue) the display; it is
    *very* eager to put itself back to sleep (shows yellow).
-   The blue dots next to the power symbol on the screen work as menu buttons.

## Legacy/Small Workstations with GPUs ("Birds")

### quail.cs.illinois.edu

-   i5 750 @ 2.67GHz Quad-core Nehalem
-   16 GiB of RAM

### grouse.cs.illinois.edu (restricted access)

-   i5 750 @ 2.67GHz Quad-core Nehalem
-   8 GiB of RAM

### partridge.cs.illinois.edu (restricted access)

-   i7 4790 @ 3.60GHz Quad-core Haswell
-   32 GiB of RAM

### appletini.cs.illinois.edu

-   Sandy Bridge Mac Mini
-   8 GiB of of RAM
-   Homebrew is installed
-   Intended as a Mac-based software test platform
-   This machine doesn\'t use the same type of user account signup as
    the rest of the shop. (Apple machines are just special in that way.)
    If you want an account, let Andreas know.

    **Q:** But, but, but: Appletini is neither a bird nor a beer!
    **A:** Apple machines are just special in that
    way.

## Retired Machines

#### pheasant.cs.illinois.edu

-   Core 2 Quad (Q9400 @ 2.66GHz)
-   4 GiB of RAM
-   2x Nvidia 2075
