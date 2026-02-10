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

## High Performance Rack-Mount Machines ("Beers")

### porter.cs.illinois.edu

-   P-Tag P10R63336
-   Location: ACB, Pod 21, Rack 3, RU 28-31
-   [2x Haswell-E 8-core Xeon](http://ark.intel.com/products/83356/Intel-Xeon-Processor-E5-2630-v3-20M-Cache-2_40-GHz)
-   64 GiB of DDR4 RAM
-   1x Nvidia Titan V
-   [NORCO RPC-470 Case](https://www.newegg.com/black-norco-rpc-470/p/N82E16811219020)
-   Network Interfaces:
    ```
    Management MAC: 0c:c4:7a:6e:02:f1 (172.22.165.101/24, acbdc32/E3`)
    enp4s0f0: 0c:c4:7a:6b:69:c2 (1G, unused, acbdc32/E4)
    enp4s0f1: 0c:c4:7a:6b:69:c3 (1G, 192.168.238.1/24, connected to OOB management port on tap.cs)
    ens5: 80:61:5f:08:ad:30 (10G, tap.cs port Te1/0/9, 192.17.58.215/25)
    ```

### stout.cs.illinois.edu

Stout is currently out of commission due to a presumed mainboard failure.
See [this issue](https://github.com/illinois-scicomp/machine-shop-maintenance/issues/82).

-   P-Tag: P10R63337
-   Location: ACB, Pod 21 Rack 3, RU 23-26
-   [2x Haswell-E 8-core Xeon](http://ark.intel.com/products/83356/Intel-Xeon-Processor-E5-2630-v3-20M-Cache-2_40-GHz)
-   64 GiB of DDR4 RAM
-   ~~1x Nvidia Titan V~~ (moved to porter for now, see [#80](https://github.com/illinois-scicomp/machine-shop-maintenance/issues/80))
-   [NORCO RPC-470 Case](https://www.newegg.com/black-norco-rpc-470/p/N82E16811219020)
-   Network Interfaces:
    ```
    Management MAC: 0c:c4:7a:6e:02:f7 (172.22.165.102/24, acbdc32/E5)
    enp4s0f0: 0c:c4:7a:6b:69:ce (1G, unused, acbdc32/E6)
    enp4s0f1: 0c:c4:7a:6b:69:cf (1G, unused)
    ens1: 80:61:5f:08:ac:a1 (10G, tap.cs port Te1/0/11, 192.17.58.216/25)
    ```

### dunkel.cs.illinois.edu

Dunkel is currently out of commission due to a presumed mainboard failure.
See [this issue](https://github.com/illinois-scicomp/machine-shop-maintenance/issues/66).

-   P-Tag P10R63450
-   Location: ACB, Pod 21, Rack 3, RU 18-21
-   [2x Broadwell-EP 12-core Xeon](https://ark.intel.com/products/91767/Intel-Xeon-Processor-E5-2650-v4-30M-Cache-2_20-GHz)
-   256 GiB of 2133 DDR4 RAM
-   [NORCO RPC-470 Case](https://www.newegg.com/black-norco-rpc-470/p/N82E16811219020)
-   Network Interfaces:
    ```
    Management MAC: 34:97:f6:5b:1d:d7 (172.22.165.137/24, `acbdc32/E8`)
    enp3s0f0: 34:97:f6:5b:1d:d5 (1G, unused, `acbdc32/E7`)
    enp3s0f1: 34:97:f6:5b:1d:d6 (1G, unused)
    ens1: 80:61:5f:08:ac:cb (10G, tap.cs port Te1/0/13, 192.17.58.138/25)
    ```
- hold `delete` to enter BIOS (takes a long time)

### koelsch.cs.illinois.edu

-   P-Tag P10R63848
-   Location: ACB, Pod 21, Rack 3, RU 13-16
-   [2x Haswell-E 10-core Xeon](https://ark.intel.com/products/81705/Intel-Xeon-Processor-E5-2650-v3-25M-Cache-2_30-GHz)
-   256 GiB of 2133 DDR4 RAM
-   1x Nvidia Titan V
-   [NORCO RPC-470 Case](https://www.newegg.com/black-norco-rpc-470/p/N82E16811219020)
-   Network Interfaces:
    ```
    Management: 0c:c4:7a:29:b9:fa (172.22.226.67/23, koelsch-mgmt.cs, `acbdc32/E9`)
    enp3s0f0: 0c:c4:7a:2b:08:40 (1G, unused, acbdc32/E10)
    enp3s0f1: 0c:c4:7a:2b:08:41 (1G, unused)
    ens5: 80:61:5f:08:ac:bc (10G, tap.cs port Te1/0/15, 192.17.58.145/25)
    ```

**NOTE:** The rack rails on this machine *lock* when it's fully pulled out. To unlock them,
pull on the O-shaped holes within the rails.

![Stupid koelsch rack lock](koelsch-rack-lock.jpg)

### lager.cs.illinois.edu

-   P-Tag P10R43047
-   Location: ACB, Pod 21, Rack 3, RU 3-4
-   Dell PowerEdge R720
    - [Manual](https://dl.dell.com/topicspdf/poweredge-r720_owners-manual_en-us.pdf)
    - [Doc index](https://www.dell.com/support/home/en-us/product-support/product/poweredge-r720/docs)
-   20 cores of Xeon 2680v2
-   128 GiB of 1866 DDR3 RAM
-   [Dell PERC H710p mini][h710p]
    -   2x 300 GB in RAID1, boils down to 300 GB OS disk
-   [Dell PERC H810 Raid Controller](https://www.dell.com/support/home/en-us/product-support/product/poweredge-rc-h810/docs)
    - Connected to 2x PowerVault MD1200
    - RAID50 with 11 disks per span, one span per enclosure (two spans total),
      one hot spare per enclosure
    - Stride unit 64k (according to Dell iDRAC)
    - DEACTIVATED
-   Netowrk Interfaces
    -   Management MAC `5c:f9:dd:fc:fc:b4` at `acbdc33/C6`
    -   Other MAC Addresses
        ```
        eno1: b8:2a:72:cf:c5:6d (10G, tap.cs port Te1/0/5, 192.17.58.137/25)
        eno2: b8:2a:72:cf:c5:6f
        eno3: b8:2a:72:cf:c5:71
        eno4: b8:2a:72:cf:c5:73
        ```
        - Numbers correspond to numbers on back
        - Previously used: `acbdc33` port `C7` (allocated, unused, previously `eno4`)

### bock.cs.illinois.edu

-   P-Tag P10R43064
-   Location: ACB, Pod 21, Rack 3, RU 5-6
-   Dell PowerEdge R720
-   20 cores of Xeon 2680v2
-   128 GiB of 1866 DDR3 RAM
-   1x Nvidia Titan V (but see [#83](https://github.com/illinois-scicomp/machine-shop-maintenance/issues/83))
-   [Dell PERC H710p mini][h710p]
-   4x1TB in RAID5(?) -> 3TB visible to OS
-   Network Interfaces
    -   Management MAC `5c:f9:dd:fe:70:76` at `acbdc33` port `C4`
    -   Others
        ```
        eno1: b8:2a:72:d6:79:60 (10G, tap.cs port Te1/0/3, 192.17.58.144/25)
        eno2: b8:2a:72:d6:79:62
        eno3: b8:2a:72:d6:79:64
        eno4: b8:2a:72:d6:79:66
        ```
        - Numbers correspond to numbers on back
    -   Previously used: `acbdc33/C5` (allocated, unused, previously `eno4`)

### tripel.cs.illinois.edu

-   P-Tag P10R43050
-   Location: ACB, Pod 21, Rack 3, RU 7-8
-   Dell PowerEdge R720
-   20 cores of Xeon 2680v2
-   128 GiB of 1866 DDR3 RAM
-   [Dell PERC H710p mini][h710p]
-   4x1TB in RAID5(?) -> 3TB visible to OS
-   2xNvidia GK110/Tesla K40m
-   Network Interfaces
    -   Management MAC `5c:f9:dd:fc:fc:8c` at `acbdc32` port `C8`
    -   Others:
        ```
        eno1: b8:2a:72:cf:a8:37 (10G, tap.cs port Te1/0/7, 192.17.58.145/25)
        eno2: b8:2a:72:cf:a8:39
        eno3: b8:2a:72:cf:a8:3b
        eno4: b8:2a:72:cf:a8:3d
        ```
        (only `eno1` is currently configured for DHCP)
        - Numbers correspond to numbers on back
    -   Previously used: `acbdc33/C3` (allocated, unused, previously `eno4`)

[h710p]: https://www.dell.com/support/home/en-us/product-support/product/poweredge-rc-h710/docs

### maerzen.cs.illinois.edu
-   Location: ACB, Pod 21, Rack 3, RU 35-36
-   Dell PowerEdge R7725
    - [Manual](https://www.delltechnologies.com/asset/en-us/products/servers/technical-support/poweredge-r7725-technical-guide.pdf)
    - [Doc index](https://www.dell.com/support/product-details/en-us/product/poweredge-r7725/resources/manuals)
-   P-Tag P10H04794
-   2xAMD EPYC 9335, 384 GiB RAM, Nvidia H200 NVL
-   Network interfaces
    -   10G NIC Port 1: 40:5B:7F:41:01:00 (192.17.58.213 / tap.cs port 17)
    -   10G NIC Port 2: 40:5B:7F:41:01:01
    -   Management port 01: patch panel T13-P3-22 / switch port ACBDC32-F19 6c:3c:8c:9a:31:17
        <https://maerzen-mgmt.cs.illinois.edu> 172.22.227.39


### ipa.cs.illinois.edu
-   Location: ACB, Pod 21, Rack 3, RU 37-38
-   Dell PowerEdge R7725 (see above for docs)
-   P-Tag P10H04795
-   2xAMD EPYC 9335, 384 GiB RAM, Nvidia H200 NVL
-   Network interfaces
    -   10G NIC Port 1: 40:5B:7F:40:99:80 (192.17.58.222 / tap.cs port 19)
    -   10G NIC Port 2: 40:5B:7F:40:99:81
    -   Management port 01: patch panel T13-P3-23 / switch port ACBDC32-F18 6c:3c:8c:9a:37:2b
        <https://ipa-mgmt.cs.illinois.edu> 172.22.227.40


### doppelbock.cs.illinois.edu
-   Location: ACB, Pod 21, Rack 3, RU 39-40
-   Dell PowerEdge R7725 (see above for docs)
-   P-Tag P10H04796
-   2xAMD EPYC 9335, 384 GiB RAM, Nvidia H200 NVL
-   Network interfaces
    -   10G NIC Port 1: 40:5B:7F:40:A7:A0 (192.17.58.223 / tap.cs port 21)
    -   10G NIC Port 2: 40:5B:7F:40:A7:A1
    -   Management port 01: patch panel T13-P3-24 / switch port ACBDC32-F17, 6c:3c:8c:9a:2f:7f
        <https://doppelbock-mgmt.cs.illinois.edu> 172.22.227.41

## Other Rack-Mount Equipment

2x [PowerVault MD1200](https://www.dell.com/support/home/en-us/product-support/product/powervault-md1200/overview) "Direct Attached Storage" (DEACTIVATED)
-   Location: ACB, Pod 21, Rack 3, RU 9-10, 11-12
-   P-Tags P10R43052, P10R43051
-   Connected to the PERC H810 on lager
-   48 TB of disk in each
-   Enclosure 0 is the bottom enclosure. Drive numbers are noted on  the right handle.
-   The stickers on some of the drives are inaccurate. They're all SEAGATE ST4000NM0023 drives.
    (The wrong stickers are because we bought some replacements on Amazon.)
-   The following command (run on lager) provides a survey of drive health:
    ```
    for i in $(seq 0 40); do echo $i ; smartctl -a /dev/bus/7 -d megaraid,$i | egrep -i 'power on|cycles|smart health|^read:|^write:'; done
    ```
    (Also helpful: browsing the iDRAC BMC web interface)

[Dell N4032F](https://www.dell.com/support/home/en-us/product-support/product/networking-n4000-series/docs) 10 Gb switch
-   Location: ACB, Pod 21, Rack 3, RU 33
-   P-Tag P10R43045
-   MAC Addresses:
    - `f8:b1:56:42:49:9a` (tap.cs.illinois.edu)
    - `f8:b1:56:42:49:9b`
-   Upstream switch port: `Te1/0/1` connected to `acbdc33/C8`
-   OOB management port (`f8:b1:56:42:49:99`) is connected to porter's enp4s0f1
    -   `192.168.238.2/24` 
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
