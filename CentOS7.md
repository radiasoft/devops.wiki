# CentOS7

## yum update

Before you run yum update, you should probably stop  services, e.g.

```sh
systemtl stop jupyterhub
```

Then run and reboot:

```sh
yum update -y
rsc
reboot
```

You'll need to [reconnect to the idrac_console](DellConsole).

After reboot, remove the old kernel:

```sh
yum remove $(rpm -qa | grep ^kernel-3 | grep -v $(uname -r))
```

## Kickstart

Edit `/etc/dhcpd/dhcpd.conf` on the dhcpd server and restart:

```sh
# Add next-server and filename lines (search in file)
systemctl restart dhcpd
```

Reboot target machine.

## Post installation

Run yum update:

```sh
sed -i.bak -e 's,^mirrorlist=http://mirrorlist,#mirrorlist=http://vault,' -e 's,^#baseurl=http://mirror.centos.org,baseurl=https://depot.radiasoft.org/yum,' /etc/yum.repos.d/CentOS-Base.repo
yum update -y
```

On host change root password & add luks key on root device (/dev/md1 or /dev/sda2):

```sh
passwd
cryptsetup luksAddKey <rootdev>
```

On the rsconf server:

```sh
bash run.sh host init <host>
```

This command will output some text that is copied to a shell on the
freshly installed machine. The output looks something like:

```sh
install -m 600 /dev/stdin /root/.netrc <<'EOF'
machine <snip>
EOF
curl <snip>
```

This will run rsconf on the machine and ask you to reboot (to turn off
ipv6). Then you will need to return the same curl command to finish
the installation.

**Note (12/2/20)**: the network didn't start after this boot, because
the network manager may not like that ifcg gets updated. ifup worked,
and then the next rsconf run removed network manager.


After reboot on host:

```sh
# might do nothing
yum remove $(rpm -qa | grep ^kernel-3 | grep -v $(uname -r))
cryptsetup luksRemoveKey <rootdev>
# enter temporary key
curl https://rsconf.radiasoft.org | install_server=https://rsconf.radiasoft.org bash
exit
ssh <host>
cat /dev/null > ~/.bash_history
exit
```

Don't forget to remove any old keys in `.ssh/known_hosts` files and `ssh <host> true` to update them.

## Anaconda issues

- [ImportError: No module named updates_disk_hook](https://forums.centos.org/viewtopic.php?t=67260) happens if no disks are recognized.

## Removing LVM/crypt/RAID (reinstalling with kickstart)

You will have to do this if the kickstart fails, because it
has started `md` on a drive(s).

```sh
mdadm --stop /dev/md/3
mdadm --zero-superblock /dev/sda
mdadm --zero-superblock /dev/sdb
dd bs=512 if=/dev/zero count=2048 of=/dev/sda
dd bs=512 if=/dev/zero count=2048 of=/dev/sda seek=$((`blockdev --getsz /dev/sda` - 2048))
dd bs=512 if=/dev/zero count=2048 of=/dev/sdb
dd bs=512 if=/dev/zero count=2048 of=/dev/sdb seek=$((`blockdev --getsz /dev/sdb` - 2048))
```

To completely unwind a mounted LVM on top an encrypted RAID:

```sh
umount /scratch
lvremove /dev/mapper/nfs-scratch
vgremove nfs
pvremove /dev/mapper/luks-nfs
cryptsetup remove /dev/mapper/luks-nfs
mdadm --stop /dev/md/3
mdadm --zero-superblock /dev/sda
mdadm --zero-superblock /dev/sdb
```

## Blinking lights on a hard drive drive

You can do this in the idrac web ui. It does not work or dell rx720.

This might not work:

```sh
yum install -y ledmon
ledctl locate=/dev/sdd
ledctl off=/dev/sdd
```

Another option is:

```sh
dd if=/dev/sdd of=/dev/null
```
## Replacing a RAID disk

If the drive is bad, locate it (above), and remove it. It will already be removed. If it is not yet bad, you can:

```sh
mdadm --manage /dev/md3 --remove /dev/sda
```

Then replace the physical disk and add it back in the array:

```sh
mdadm --manage /dev/md3 --add /dev/sda
mdadm --query --detail /dev/md3
/dev/md3:
           Version : 1.2
     Creation Time : Thu Feb  8 17:03:18 2018
        Raid Level : raid1
        Array Size : 7813895488 (7451.91 GiB 8001.43 GB)
     Used Dev Size : 7813895488 (7451.91 GiB 8001.43 GB)
      Raid Devices : 2
     Total Devices : 2
       Persistence : Superblock is persistent

     Intent Bitmap : Internal

       Update Time : Wed Dec  4 22:32:00 2024
             State : clean, degraded, recovering
    Active Devices : 1
   Working Devices : 2
    Failed Devices : 0
     Spare Devices : 1

Consistency Policy : bitmap

    Rebuild Status : 0% complete

              Name : localhost.localdomain:3
              UUID : 1e921f83:69c7627a:523c4bdb:9d9e6a78
            Events : 916688

    Number   Major   Minor   RaidDevice State
       2       8        0        0      spare rebuilding   /dev/sda
       1       8       16        1      active sync   /dev/sdb
```


## Setting up an encrypted RAID disk

Mirrors should be setup with two drives each. If you setup a mirror with --num-devices=4,
say, it will be 4 copies of the same data, not 2x2. You need RAID1+0 (RAID10) for spanning multiple
drives in a mirror, but this will stripe the encrypted data, which means in a catastrophe, you'll
never be able to recover anything. Rather, setup mirror pairs, encrypt them, create physical volumes (PVs),
and then form into a single volume group. Reference: https://linuxgazette.net/140/pfeiffer.html

Find the devices:

```sh
lsblk -o +UUID
lsscsi
```

Create the RAID array(s):

```sh
mdadm --create --verbose --metadata 1.2 /dev/md/3 --level=1 --raid-devices=2 /dev/sda /dev/sdb
mdadm --create --verbose --metadata 1.2 /dev/md/4 --level=1 --raid-devices=2 /dev/sdc /dev/sdd
# update /etc/mdadm.conf by hand (eliminating name=, confusing and unnecessary)
mdadm --detail --scan >> /etc/mdadm.conf
emacs /etc/mdadm.conf
cat /proc/mdstat
```

Wait for RAID array to be completely rebuilt.

Encrypt each RAID disk with the same key and create PVs:

```sh
vgname=nfs
mkdir -m 700 -p /etc/luks
keyfile=/etc/luks/$vgname
emacs $keyfile
# remove newline or create another way
tr -d '\012' < $keyfile | dd of=$keyfile
cryptsetup luksFormat --type luks2 /dev/md/3 $keyfile
cryptsetup luksFormat --type luks2 /dev/md/4 $keyfile
cryptsetup luksOpen --key-file=$keyfile /dev/md/3 luks-md3
cryptsetup luksOpen --key-file=$keyfile /dev/md/4 luks-md4
pvcreate /dev/mapper/luks-md3
pvcreate /dev/mapper/luks-md4
```

Update `/etc/crypttab` with keyfile:

```sh
lsblk -o +UUID
set
echo "luks-md3 UUID=<uuid> $keyfile" >> /etc/crypttab
echo "luks-md4 UUID=<uuid> $keyfile" >> /etc/crypttab
```

Create the volume group and logical volumes and mount

```sh
vgname=nfs
lvname=jupyterhub
mount=/srv/$lvname
vgcreate $vgname /dev/mapper/luks-md3 /dev/mapper/luks-md4
lvcreate -L 4TB $vgname -n $lvname
mkfs -t xfs -n ftype=1 /dev/mapper/$vgname-$lvname
echo "/dev/mapper/$vgname-$lvname $mount xfs defaults 0 0" >> /etc/fstab
mkdir -m 700 -p $mount
mount $mount
```

## Extending LVM/crypt/RAID

Figure out which devices, but physical slot (lssci) and the new mdadm device name:

```sh
lsblk -o +UUID
lsscsi
mdadm --detail --scan
```

Create the mirror with mdadm device name (e.g. `6`) and devices (e.g. `sdj` and `sdk`):

```sh
mdadm --create --verbose --metadata 1.2 /dev/md/6 --level=1 --raid-devices=2 /dev/sdj /dev/sdk
```

Find the UUID of the new device and add to mdadm.conf:

```sh
mdadm --detail --scan
emacs /etc/mdadm.conf
```

Create the luks device:

```sh
keyfile=/etc/luks/bkp
cryptsetup luksOpen --key-file=/etc/luks/bkp /dev/md/6 luks-md6
cryptsetup luksFormat --type luks2 /dev/md/6 /etc/luks/bkp
```

Add UUID and device to `/etc/crypttab`:

```sh
lsblk -o +UUID|grep md6.*raid
emacs /etc/crypttab
```

Create pv and add to vg:

```sh
pvcreate /dev/mapper/luks-md6
vgextend bkp /dev/mapper/luks-md6
```

# OTHER NOTES

## WiFi

You need to [disable random mac addresses](https://www.dropbox.com/sh/s1wzjtlt0w86u9m/AABQ_e7OmqynQC3MPqAzKrX2a?dl=0) in `/etc/NetworkManager/NetworkManager.conf`:

```text
[device]
wifi.can-rand-mac-address=no
```

After this, use `nmtui` to configure the device. You have to modify
`/etc/wpa_supplicant/wpa_supplicant.conf` with the network configuration:

```text
network={
    ssid="<SSID>"
    key_mgmt=WPA-PSK
    scan_ssid=1
    psk=<long hex string>
}
```

The [/etc/sysconfig/network-scripts/ifcfg-ssid](https://www.centos.org/forums/viewtopic.php?t=58765)
looks something like:

```text
ESSID=<ssid>
MODE=Managed
KEY_MGMT=WPA-PSK
MAC_ADDRESS_RANDOMIZATION=default
TYPE=Wireless
PROXY_METHOD=none
BROWSER_ONLY=no
BOOTPROTO=dhcp
DEFROUTE=yes
IPV4_FAILURE_FATAL=no
IPV6INIT=yes
NAME=<ssid>
UUID=bla-bl-bal
DEVICE=wlp2s0
ONBOOT=yes
USERS=root
IPV6_AUTOCONF=yes
IPV6_DEFROUTE=yes
IPV6_FAILURE_FATAL=no
IPV6_ADDR_GEN_MODE=stable-privacy
```

## Interactive Installation

You should use ctrl-alt-F1 in X11 to get to the tmux screen.

* ctrl-b 2 gets to the shell window
* /tmp/anaconda.log will help debug kickstart

## Kickstart on USB

An easy kickstart is to name a USB key `OEMDRV` and put a `ks.cfg` in the
root directory. This doesn't work on Mac OS, because it writes illegal
files (e.g. `.Trashes`) for FAT16. This can be fixed up in rescue mode.

It doesn't always work automatically so so just specify inst.ks on the
on the boot line. Go to the boot menu, select "Install" (i) and then tab. Add:


```text
inst.ks=hd:LABEL=OEMDRV
```

# https://github.com/rhinstaller/pykickstart/blob/master/docs/kickstart-docs.rst

# https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/installation_guide/sect-kickstart-syntax

# https://docs-old.fedoraproject.org/en-US/Fedora/23/html/Installation_Guide/sect-kickstart-examples.html

Here's a sample ks.cfg:

```text
auth --enableshadow --passalgo=sha512
zerombr
text
firewall --disabled
firstboot --disable
selinux --disabled
keyboard --vckeymap=us --xlayouts='us'
lang en_US.UTF-8
network  --bootproto=dhcp --device=enp3s0 -ipv6=ignore --activate
#network  --bootproto=static --device=em2 --gateway=10.10.10.1 --ip=10.10.10.10 --nameserver=8.8.8.8 --netmask=255.255.255.0 --ipv6=ignore --activate
network --hostname=localhost.localdomain
rootpw --iscrypted $1$truIB6el$usCWVY0UajwNoNh1VpwHE.
services --enabled="chronyd"
timezone Etc/UTC --isUtc
bootloader --append=" crashkernel=auto" --location=mbr --boot-drive=sda
clearpart --all --initlabel --drives=sda
# Needed if UEFI enabled https://access.redhat.com/solutions/1369253
part /boot/efi --fstype="efi" --ondisk=sda --size=200
part /boot --fstype="xfs" --ondisk=sda --size=1024
part pv.1 --fstype="lvmpv" --ondisk=sda --size=1024 --grow --asprimary
volgroup centos --pesize=4096 pv.1
logvol /  --fstype="xfs" --size=5121 --name=root --vgname=centos
logvol swap  --fstype="swap" --size=4096 --name=swap --vgname=centos
logvol /home  --fstype="xfs" --size=5120 --name=home --vgname=centos
skipx
reboot
%packages
@^minimal
@core
chrony
kexec-tools
%end
```

To debug, you really need to specify the config file on the boot line. Go to the
boot menu, select "Install" (i) and then tab. Add:

```text
inst.ks=hd:LABEL=OEMDRV
```

This will produce better error messages. The implicit `OEMDRV` silently fails and
goes to graphical install.

Some references:

* http://www.golinuxhub.com/p/kickstart-configuration-for-rhel6.html
* https://www.alteeve.com/files/an-cluster/ks/generic_server_rhel6.ks

## IPMI

Use ipmiutil:

```sh
yum install -y ipmiutil
```

connect to the BMC:

```sh
ipmiutil config -l -E -N $ip -U root
ipmiutil sol -E -N $ip -U root -a -V 4
```

Set your terminal window to 80x25.

Make sure you are setup for SOL. On Dell 2950:

Remote Access >> Configuration >> Serial

* Direct Console Terminal Mode
* Baud Rate 115
* Channel Privilege Level Limit Adminstrator

Remote Access >> Configuration >> Serial over LAN Configuration

* Enable Serial Over LAN [x]
* Baud Rate 115.2kbps
* Channel Privilege Level Limit Administrator

## VLAN

VLAN tagging is useful segregate the same physical network, and necessary with a blade chassis like
m1000e. You have to load 8021q, and setup the interface (e.g. for enp3s0 on VLAN 13):

```sh
modprobe 8021q
# permanent
echo 8021q > /etc/modules-load.d/rsconf-8021q.conf
cd /etc/sysconfig/network-scripts
cat > ifcfg-enp3s0.13 <<'EOF'
VLAN=yes
DEVICE=enp3s0.13
IPADDR=192.168.13.27
GATEWAY=""
NETMASK=255.255.255.0
BOOTPROTO=static
DEVICE=enp3s0.13
ONBOOT=yes
DEFROUTE=no
IPV6INIT="no"
EOF
ifup enp3s0.13
```

## dhcpd

Setting up a dhcpd:

```sh
yum install -y dhcp
cat > /etc/dhcp/dhcpd.conf <<'EOF'
option domain-name "bivio.biz";
option domain-name-servers 8.8.8.8;
default-lease-time 600;
max-lease-time 7200;
subnet 192.168.13.0 netmask 255.255.255.0 {
  range 192.168.13.100 192.168.13.199;
}
EOF
systemctl start dhcpd
```

## augeas

Something to consider is [augeas.net](http://augeas.net). Here's an
[example](https://zonalivre.org/2015/12/06/centos-7-kickstart-file/):

```sh
augtool -s <<EOF
#root login needs to be enabled during initial setup so the project specific scripts can be executed
set /files/etc/ssh/sshd_config/PermitRootLogin yes

#This saves time during vm startup
set /files/etc/grub.conf/timeout 0

#Removed because otherwise user install scripts can't use sudo
rm /files/etc/sudoers/Defaults[requiretty]
EOF
```

## Extend XFS LVM

```sh
pvcreate /dev/mapper/luks-md6
vgextend centos /dev/mapper/luks-md6
lvextend -l 100%FREE /dev/centos/home
xfs_growfs /home
```

## Diag

What ports are listening:
```sh
ss -nlput
Netid State      Recv-Q Send-Q           Local Address:Port                          Peer Address:Port
udp   UNCONN     0      0                    127.0.0.1:323                                      *:*                   users:(("chronyd",pid=1290,fd=1))
udp   UNCONN     0      0                          ::1:323                                     :::*                   users:(("chronyd",pid=1290,fd=2))
tcp   LISTEN     0      128                          *:22                                       *:*                   users:(("sshd",pid=1730,fd=3))
tcp   LISTEN     0      100                  127.0.0.1:25                                       *:*                   users:(("master",pid=1939,fd=13))
tcp   LISTEN     0      128                         :::22                                      :::*                   users:(("sshd",pid=1730,fd=4))
tcp   LISTEN     0      100                        ::1:25                                      :::*                   users:(("master",pid=1939,fd=14))
```

## ssh-keygen

To generate an ssh key:

```sh
ssh-keygen -t ed25519
```

Interesting details on ssh config:

https://security.stackexchange.com/questions/143442/what-are-ssh-keygen-best-practices
https://stribika.github.io/2015/01/04/secure-secure-shell.html

## PXE

https://alteeve.com/w/Setting_Up_a_PXE_Server_on_an_RPM-based_OS


## Notes

https://dougvitale.wordpress.com/2011/12/21/deprecated-linux-networking-commands-and-their-replacements/


http://stackblog.us/2016/04/18/how-to-remotely-install-centosrhel-7-with-an-idrac-express/


## software raid install

Installing with software raid. Can only really do with kickstart:

https://www.alteeve.com/w/Install_CentOS7_with_Software_RAID_1


## rescue mode

It won't mount partitions so you need to madam:


```sh
mdadm --examine --scan >> /etc/mdadm.conf
mdadm --assemble --scan
# might need: pvscan; vgscan; vgchange -ay
mount /dev/mapper/centos-root /mnt/sysimage
```


## Swap

I've decided that not only is swap not useful, but it's a security issue. If a machine crashes, whatever is in swap is available unless it is encrypted, which is why people recommend encrypted swap.

[Do we really need swap in modern systems](https://www.redhat.com/en/blog/do-we-really-need-swap-modern-systems) on redhat.org says that we do. The article assumes you don't know what you are doing. If you really care, you'll get an email when there is "memory pressure" on the system, e.g. when 80% of RAM gets consumed, not when it swaps.

My experience with swap is that when the system has to swap, it's usually due to too many processes (due to some bug), and you can't get into the system any way.

For diskless machines, swap makes no sense, of course. The logic extends to diskful systems: just because you have a disk, doesn't mean you should use it to extend RAM.

Modern memory is 1500x faster (or more) than (fast) SSD and 100,000x faster than magnetic media. For all intents and purposes, a system cannot function with these scale factors. Our need to comply with NIST 800-171 makes swap even slower.

So, for now, I am deciding not to swap.


## Systemd "loaded bad"

SYSV init scripts [show up as "bad"](https://askubuntu.com/a/836155)
in `systemctl status`:

```sh
# systemctl status network -l
network.service - LSB: Bring up/down networking
   Loaded: loaded (/etc/rc.d/init.d/network; bad; vendor preset: disabled)
   Active: active (exited) since Mon 2018-01-08 00:19:46 UTC; 2 weeks 6 days ago
     Docs: man:systemd-sysv-generator(8)
   Memory: 0B
```

"bad" is fine.

## Booting Single User

The boot command is rather noisy, but you have to scroll to the bottom to add the `single`
keyword and then type control-X to initiate the boot:

![Step 1: boot menu](CentOS7-single-1-boot.png)
![Step 2: edit "e"](CentOS7-single-2-edit.png)
![Step 3: add "single"](CentOS7-single-3-single.png)
