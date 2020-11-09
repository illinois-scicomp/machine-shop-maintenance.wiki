## Machine set-up checklist
### Installing Debian

#### Getting the the Debian Installer Going

**Download** the netinst image from the [Debian installer page](https://www.debian.org/devel/debian-installer/)

* use daily snapshot
* download AMD64 netinst .iso
* Mac:
     * plug in usb
     * `diskutil list` to note the `/dev/diskN`
     * `diskutil unmountDisk /dev/diskN`
     * `sudo dd if=./debian-testing-amd64-netinst.iso of=/dev/rdiskN bs=1m` (note the `rdiskN` for faster speeds)
     * `diskutil eject /dev/diskN`

#### Setup

* (optional) Graphical Install
* missing firmware files `rtl_nic/...`; click `no` to ignore the first time
* generate and note a random root password
* create fake user say `setupuser` (the full user list will be read from `userdb.yml`).

#### Partitioning

* boot partition, either
    * BIOS: 1gig ext4 for /boot
    * EFI (newer machines): 250 MB EFI partition. (If over 250 MB, the EFI partition will fail)
* give SWAP at 2x RAM
* Create another partition, set "use for" to "Software RAID"
* Select "Configure Software RAID". Create a RAID1 set, add a partition (for initially degraded operation) or two.
  Note the partitions have to be exactly the same size. Click Finish. Once done, `/dev/md0' should be available to use for the root file system. Use ext4! No experiments! ;)
* If moving from an old btrfs RAID setup, simply overwrite one of the old partitions. It should still be mountable with `-o degraded` after.

Note: on an EFI machine (all newer machines):

* make sure to use EFI boot to start the installer. (set BIOS to "(U)EFI boot only", turn "CSM" off)
* Use a GPT partition table.

Note: to log in:

* After OS install, ssh as `setupuser`.  Then `su - root` with the password

#### Network/Systemd Setup

There's an old-style way to configure networking and name resolution on Debian
(`networking.service`, `ifup/ifdown`, `/etc/networking/interfaces`). These steps
disable that and let [systemd](https://www.freedesktop.org/wiki/Software/systemd/) and its components
[networkd](https://www.freedesktop.org/software/systemd/man/systemd-networkd.service.html)
and [resolved](https://www.freedesktop.org/wiki/Software/systemd/resolved/)
handle these aspects.

In particular, this gets boot ordering right so that NFS mounts happen automatically.

```
# remove network-manager, which is a tool to manage networking on laptops
apt remove network-manager

# disables the old networking service
systemctl status networking.service
systemctl disable networking.service

# enable the new stuff
systemctl enable systemd-networkd.service
systemctl enable systemd-resolved.service
```

Next, configure the network. Typically, all you'll need is a file
`/etc/systemd/network/80-dhcp.network` containing something like:

```
[Match]
MACAddress=6c:f0:49:75:5c:69

[Network]
DHCP=yes
```

(You'll need to change the MAC address.)

Next, reboot. If `network-manager` was installed, `/etc/resolv.conf` may be a
relic symlink that points to something `network-manager` created. If so, that's
safe to delete. It'll get recreated on next boot.

IMPORTANT: you will need to link `/etc/resolv.conf` with `ln -s /run/systemd/resolve/resolv.conf /etc/resolv.conf` after reboot.

### User Database

(Optional)  Update the `userdb.yml` file on `porter` with restricted hosts if the machine will be restricted.

### NFS

*   (On `lager`) Edit `/etc/exports` to allow new host, run `exportfs -a`.
*   `apt install nfs-common`
*   `mkdir /shared`
*   Add the following entries to `/etc/fstab`:
    ```
    lager.cs.illinois.edu:/lager/shared /shared nfs rw,sync,hard,intr 0 0
    ```
*   `mount /shared`

### Initial Setup

 * Configure SSH in `/etc/ssh/sshd_config`: 
  * Leave `PermitRootLogin prohibit-password` in 
  * Set `PasswordAuthentication no`
 * then restart `sshd`: `service ssh restart`
 * `/shared/config/update.sh` (This is "idempotent", i.e. safe to rerun at any time.)

### Packages

 * upgrade all installed packages: `apt upgrade`
 * (optional) Grab package list from other machine using `aptitude search '~i !~M' -F '%p'`

### User Management

User management
1.  Add `extrausers` to the following lines in `/etc/nsswitch.conf`:
    ```
    passwd:         ... extrausers
    group:          ... extrausers
    shadow:         ... extrausers
    ```
1.  Update the default editor to vim: `update-alternatives --config editor`
1.  Use `visudo` to add `extrasudo` group access to sudo.
    ```
    %extrasudo      ALL=(ALL:ALL) ALL
    ```

### Cron/Mail
1.  Uninstall and purge `anacron`, install `cronie`, add `MAILFROM=andreask@illinois.edu` to crontab

    On cron fail, MAILFROM will be set to root@cs.illinois.edu. UIUC doesn't
    like that. This should be changed to lukeo@ or andreask@.

1.  Mail
    *   install `exim4`
    *   edit `/etc/exim4/update-exim4.conf.conf`, edit the following settings while changing `porter` to your new host:
        ```
        dc_eximconfig_configtype='satellite'
        dc_other_hostnames='porter.cs.illinois.edu'
        dc_readhost='porter.cs.illinois.edu'
        dc_smarthost='express-smtp.cites.uiuc.edu'
        dc_hide_mailname='true'
        ```

    * Run `update-exim4.conf`
    * Run `systemctl restart exim4`
1.  Change the alias in `/etc/aliases` to `root: andreas@tiker.net, lukeo@illinois.edu`

### Prometheus Monitoring

1.  Install `prometheus-node-exporter`
1.  Enter the node into `/etc/prometheus/prometheus.yml` (under `machine_shop`) on porter
1.  On a GPU machine:
    1.  Clone <https://github.com/zhebrak/nvidia_smi_exporter.git> into `/opt`.
    1.  `go build` (may require `apt install golang`)
    1.  Drop this text file into `/etc/systemd/system/nvidia-smi-exporter.service`:
        ```
        [Unit]
        Description=GPU Monitoring

        [Service]
        ExecStart=/opt/nvidia_smi_exporter/nvidia_smi_exporter

        [Install]
        WantedBy=multi-user.target
        ```
    1.  `systemctl daemon-reload`
    1.  `systemctl enable nvidia-smi-exporter`
    1.  `systemctl start nvidia-smi-exporter`
    1.  Add `hostname:9101` to `/etc/prometheus/prometheus.yml` (under `machine_shop`) on porter.

### Other stuff

*   Dell RAC/iDRAC configuration utility (`racadm`) ([Context](http://linux.dell.com/repo/community/openmanage/))

    Add this Debian repo to `/etc/apt/sources.list`:
    ```
    deb https://linux.dell.com/repo/community/openmanage/950/focal focal main
    ```
    Then install `srvadmin-idracadm7` via `apt`.

    This installs `/opt/dell/srvadmin/bin/idracadm7`, which has helpful help screens.

*   GPUs
    * Use aptitude to install `nvidia-cuda-toolkit` and `nvidia-opencl-icd`.
    * Profiling might only work after a reboot
    * Access for `gpu` group (currently wide-open)
*   Firewall holes
    * TODO: update these instructions
*   Andreas: CI runner
    * TODO: update these instructions
*   install `ipmitool`.  Then `ipmi_devintf` into `/etc/modules`
*   Installing Docker?  Stick this into `/etc/openmpi/openmpi-mca-params.conf`:
    ```
    btl_tcp_if_exclude = docker0
    ```

## User Database

A shared user database is maintained in `/etc/scicomp-users/userdb.yml` on `porter`. (Do not edit the database elsewhere--it will be overwritten.)

To create a user, do the following:

 1. `cd /etc/scicomp-users`
 1. `vim userdb.yml` to add the user
 1. `./passwd.sh USERNAME` to set their password (only needed if they need sudo)
 1. `./update.sh`
 1. A cron job runs on all attached machines every ten minutes that propagates the changes.
 1. Subscribe them to the mailing list: `scicomp-machines@lists.cs.illinois.edu` at <https://lists.cs.illinois.edu>.

## GPU Access
GPU access is by the group `gpu`.

For AMD cards, just add the [rocm](https://rocm.github.io/ROCmInstall.html) user-space repo and use the distribution kernel.

## OpenCL
The AMD and Nvidia OpenCL implementations (and the GPU drivers) are available
as packages from Debian. Also install `opencl-headers`. The Intel
implementation must be installed by hand.

## NFS Notes

Roughly followed this guide: <https://www.howtoforge.com/install_nfs_server_and_client_on_debian_wheezy>

The basic steps:
1.  install nfs-common (and nfs-kernel-server) on porter (server) and client (e.g. stout)
1.  (server only at setup) create `shared` on porter:
    ```
    mkdir /shared
    chown root:root /shared
    chmod 755 /shared
    ```

1.  (on server for each new client) On porter, add a line like this for each client in `/etc/exports`:
    ```
    /shared stout.cs.illinois.edu(rw,sync,fsid=0,crossmnt,no_subtree_check,no_root_squash)
    ```
    then `/etc/init.d/nfs-kernel-server restart`
1.  (on each new client) create shared in the same way and then add the mount point to `/etc/fstab`:
    ```
    porter.cs.illinois.edu:/shared /shared nfs rw,sync,hard,intr 0 0
    ```
1.  reload `fstab` with `mount -a`
1.  `/etc/scicomp-users/update.sh` will set up `~/shared` directory.  run once to setup (optional)

## CUDA

While Debian does package Nvidia drivers, it is sometimes necessary to play "version bingo". To manually install the drivers

 1. Run the driver `.run` file.
 1. Run the CUDA toolkit `.run` file like so: `PERL5LIB=. bash cuda_8.0.61_375.26_linux-run --override`
 1. Add `/usr/local/cuda/bin` to the `$PATH` in `/etc/login.defs` and `/etc/profile`. (seems to cover bash and zsh)

## Remote Management

### SuperMicro-based (porter, stout, koelsch)

- VPN to campus
- Use iKVM/HTML5 under Remote Control

### ASUS-based

(dunkel only)

<https://velenux.wordpress.com/2017/06/07/workaround-for-javaws-jnpl-error-cannot-grant-permissions-to-unsigned-jars/>
<https://www.cyberciti.biz/datacenter/bmc-ipmi-kvm-java-applets-broken-with-java-security-update/>

Use Firefox, not Chrome.

There’s an emergency and you’re trying to log on that ancient KVM/iLO/iDRAC and you’re getting an error like:
	
```
net.sourceforge.jnlp.LaunchException: Fatal: Application Error: Cannot grant permissions to unsigned jars.
```

Quick workaround:

Find the java.security file. Debian: /etc/java-8-openjdk/security/java.security

```
jdk.jar.disabledAlgorithms=MD2, MD5, RSA keySize < 1024
```

Comment it out, copy it, delete the MD5 string.
	
```
#jdk.jar.disabledAlgorithms=MD2, MD5, RSA keySize < 1024
jdk.jar.disabledAlgorithms=MD2, RSA keySize < 1024
```

Now download the JNLP file from the web interface and run

```
javaws -nosecurity jviewer.jnlp
```

### From off-campus

IPMIView via VNC on stout, connected through EWS works.
