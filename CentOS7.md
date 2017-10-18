# CentOS7

##

You need to setup the following:

1. Network: IPv4 manual; DNS 8.8.8.8; Search bivio.biz; (Do not set hostname.)
1. Software: Minimal install
1. Disk: Maybe need to reclaim space if machine was installed already. Use automatic partitioning.
1. Begin installation
1. Root: set password. Do not create any users.

After the install, init rsonf with key.

set the hostname and install salt:

```bash
curl radia.run | bash -s /rsconf
```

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

## Notes

https://dougvitale.wordpress.com/2011/12/21/deprecated-linux-networking-commands-and-their-replacements/


http://stackblog.us/2016/04/18/how-to-remotely-install-centosrhel-7-with-an-idrac-express/
