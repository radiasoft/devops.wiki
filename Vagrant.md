# Vagrant Notes

## Setting Timezone

VMs are configured to display in UTC, but you can display the time by modifying ~/.post_bivio_bashrc:

```sh
echo export TZ=America/Denver >> ~/.post_bivio_bashrc
. ~/.bashrc
```

## Starting Vagrant Manually

On Windows, you will have to start your Vagrant VM manually. You can
run these same commands on Linux or the Mac, but it's more work,
especially since there's no automated way to bind ports and volumes.

It makes sense to do this from a clean directory:

```cmd
mkdir vagrant
cd vagrant
```

You could use `vagrant init`, but it will run into problems with guest
additions. We recommend you create the `Vagrantfile` manually in the
directory you just created with a text editor:

```ruby
Vagrant.configure(2) do |config|
  config.vm.box = "radiasoft/beamsim"
  config.vm.hostname = "rs"
  config.ssh.forward_x11 = true
end
```

Then download and boot the virtual machine (VM) image (e.g. `radiasoft/beamsim`)
from the Vagrant repository with the following command:

```cmd
vagrant up
```

The first time you run this command, it will fail with something like:

```cmd
/sbin/mount.vboxsf: mounting failed with the error: No such device
```

This is caused by the VirtualBox "guest additions" not matching the version
of the VirtualBox software on your computer.

To update the "guest additions" for VirtualBox, you'll need to get
the version from VirtualBox on your computer.  Start the VirtualBox GUI
and and looking under the "About" menu.

The version is everything before the `r`. In this example, the value
is `4.3.28`. You will replace `YOUR-VERSION-HERE` in the following example
with your version number (e.g. `4.3.28`) when you execute the following
sequence of commands:

```bash
vagrant ssh -c "sudo su -"
v=YOUR-VERSION-HERE
yum remove -q -y VirtualBox-guest kmod-VirtualBox
curl -L -O http://download.virtualbox.org/virtualbox/$v/VBoxGuestAdditions_$v.iso
mount -t iso9660 -o loop VBoxGuestAdditions_$v.iso /mnt
sh /mnt/VBoxLinuxAdditions.run
umount /mnt
rm -f VBoxGuestAdditions_$v.iso
exit
```

In your shell/command prompt, type:

```cmd
vagrant reload
```

After your VM boots, login to your VM as follows on Windows:

```cmd
set DISPLAY=localhost:0
vagrant ssh
```

You can also add `DISPLAY=localhost:0` to your user environment in the Control Panel
so that you don't have to type the `set` command each time.

On the Mac or Linux, you would type:

```sh
vagrant ssh
```

On the Mac, XQuartz automatically sets your `$DISPLAY` variable.
## Installing Vagrant on Mac

* [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
* [Vagrant](https://www.vagrantup.com/downloads.html)

### Installing VirtualBox on Mac OS X (Catalina)

There is a known permission issue for VirtualBox install so [follow these instructions](https://apple.stackexchange.com/a/300518) to do the install. Open System Preferences then Security & Privacy, and when the install fails, you'll need to allow Oracle, and reinstall.


### Automated install

The easiest way to get a Sirepo development environment on a Mac is:

```sh
curl https://radia.run | bash -s vagrant-sirepo-dev
```

You still have to install Vagrant and VirtualBox. The script will create the VM and install a number of (not all) codes required by Sirepo. It will workaround a number of problems with time syncing, audio, etc. It wil

### Manual steps

You should install the `vagrant-vbguest` plugin. Once vagrant is installed, run:

```sh
vagrant plugin install vagrant-vbguest
```

If you want to run X11 applications (e.g. RadTrack), you will need to
install an X11 server:

* [XQuartz](http://www.xquartz.org)


## Installing Vagrant on Windows

You need to download and install the following (in order):

* [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
* [SSHWindows](http://www.mls-software.com/opensshd.html)
* [Vagrant](https://www.vagrantup.com/downloads.html)

If you want to run X11 applications (e.g. RadTrack), you will need to
install an X11 server:

* [VcXsrv](https://sourceforge.net/projects/vcxsrv/)

You'll need to reboot and start vcxsrv manually.

### Initial Vagrantfile

If you are just booting a new machine, use this:

```
Vagrant.configure(2) do |config|
  config.vm.box = "radiasoft/beamsim"
  config.vm.hostname = 'v'
  config.ssh.forward_x11 = false
  config.vm.synced_folder ".", "/vagrant", disabled: true
end
```

You'll need to install guest additions to match your host so use
[bivio_vagrant_ssh](https://github.com/biviosoftware/home-env/blob/master/bin/bivio_vagrant_ssh), which
will be faster in any event, because it caches the ssh command.

### Private network

To add a private network, add this to your `Vagrantfile` and `vagrant reload`:

```ruby
config.vm.network "private_network", ip: "10.0.0.2"
```

The host will take IP address `1` so don't use that.

If you see this:

```
==> default: Setting hostname...
The following SSH command responded with a non-zero exit status.
Vagrant assumes that this means the command failed!

service network restart

Stdout from the command:

Restarting network (via systemctl):  [FAILED]

Stderr from the command:

Job for network.service failed. See "systemctl status network.service" and "journalctl -xe" for details.
```

Clear your arp cache. On Linux and Mac OS X:

```bash
sudo arp -a -d
```

## VM Time Sync on Mac OS X

On the Mac, the time synchronization will happen with the VirtualBox
guest additions. The curl installer should configure these
properly. If the time is correct, you are done with this section.

Sometimes guest additions fail with new versions of VirtualBox. The
easiest way to check if they are running is to ask systemd:

```sh
$ systemctl is-active vboxadd
active
```

If it doesn't say active, you've got a problem, and you will need to
reload VirtualBox with `vagrant reload`.

Another problem might be that `chronyd` or `timesyncd` is started by
systemd via a system update. Check to make sure they aren't running:

```sh
$ systemctl is-active systemd-timesyncd
inactive
$ systemctl is-active chronyd
inactive
```

If either of these are active, you need to disable them:

```sh
$ sudo systemctl stop systemd-timesyncd
$ sudo systemctl disable systemd-timesyncd
Removed /etc/systemd/system/multi-user.target.wants/systemd-timesyncd.service.
$ sudo systemctl stop chronyd
$ sudo systemctl disable chronyd
Removed /etc/systemd/system/multi-user.target.wants/chronyd.service.
```

If the time is still not synchronizing, it could be that the
VirtualBox configuration is wrong. On the Mac, in the VM directory,
run:

```sh
$ VBoxManage guestproperty get $(<.vagrant/machines/default/virtualbox/id) /VirtualBox/GuestAdd/VBoxService/--timesync-set-threshold
Value: 5000
$ VBoxManage getextradata $(< .vagrant/machines/default/virtualbox/id) VBoxInternal/Devices/VMMDev/0/Config/GetHostTimeDisabled
Value: 0
```

If these values are not the same as the above, run:

```sh
$ VBoxManage guestproperty set $(<.vagrant/machines/default/virtualbox/id) /VirtualBox/GuestAdd/VBoxService/--timesync-set-threshold 5000
$ VBoxManage setextradata $(< .vagrant/machines/default/virtualbox/id) VBoxInternal/Devices/VMMDev/0/Config/GetHostTimeDisabled 0
```

Do not run this command:

```sh
timedatectl status
```

It will *start* NTP which is not something you want with VirtualBox so
you will need to disable systemd-timesyncd


## VM Time Sync on Windows

On Windows, you need to run timesyncd. See if it is active:

```sh
$ systemctl is-active systemd-timesyncd
active
```

If it is not active. you'll need to add this configuration:

```bash
sudo su -
mkdir -p /etc/systemd/system/systemd-timesyncd.service.d
echo -e "[Unit]\nConditionVirtualization=" > /etc/systemd/system/systemd-timesyncd.service.d/allow_virt.conf
systemctl daemon-reload
systemctl enable systemd-timesyncd.service
systemctl start systemd-timesyncd.service
```

## Installing Vagrant on CentOS 7

Commands run as root:

```sh
yum-config-manager --add-repo http://download.virtualbox.org/virtualbox/rpm/rhel/virtualbox.repo
yum makecache fast
yum install kernel-devel
yum install VirtualBox-5.2
usermod -a -G vboxusers <you>
yum install https://releases.hashicorp.com/vagrant/2.1.5/vagrant_2.1.5_x86_64.rpm
```


## Dump vm info

```
vboxmanage showvminfo 'my_vm'
```

### Use NFS to sync folders

The default syncing mechanism is slow. You can switch to NFS on Mac (not Windows). Here's what you'll need to do
on the Mac (assumes NFS is already running):

```
touch /etc/exports
chmod 644 /etc/exports
```

Vagrant needs to read this file as an ordinary user.

Edit the Vagrantfile:

```
config.vm.synced_folder ".", "/vagrant", type: "nfs", mount_options: ["nolock,vers=3,udp"]
```

Note that locking doesn't seem to work. I gets this error:

```
mount.nfs: rpc.statd is not running but is required for remote locking.
mount.nfs: Either use '-o nolock' to keep locks local, or start statd.
mount.nfs: an incorrect mount option was specified
```

service `nfslock` is started, and no amount of fiddling seemed to fix this.

When you reload, you'll be prompted to sudo on the host so that it can modify /etc/exports.

## VirtualBox setup private network

List the interfaces:

```
vboxmanage list hostonlyifs
```

```
Create the host-only interface:
$ vboxmanage hostonlyif create
0%...10%...20%...30%...40%...50%...60%...70%...80%...90%...100%
Interface 'vboxnet5' was successfully created
```

Set the IP address (netmask defaults to /24):

```
vboxmanage hostonlyif ipconfig vboxnet5 --ip 10.10.10.1
```

Setup the network adapter (nic2, because nic1 has to be NAT):

```
vboxmanage modifyvm my_vm --hostonlyadapter2 vboxnet5
vboxmanage modifyvm my_vm --nic2 hostonly
```

Then you have to modify your network config to be static. We have DNS
hostnames `z1.bivio.biz` (host), `z2.bivio.biz` (first guest), etc. This allows you
to setup SSL with `*.bivio.biz` cert.

I'd recommend using a block, say, `z10`, `z11`, and `z12` to setup a cluster associated with one application
that way you can have different blocks (up to z50 right now) for the different hosts. You can also use these
IPs for Docker, which is why they are `zN` and not `vN`.

### Windows 8.1 Configuring Host Adapter

Little arrow in the lower left to get to Apps

![Little arrow in lower left to get to Apps](i/win-8.1-nic2-0.png)

PC Settings under P:

![PC Settings under P](i/win-8.1-nic2-1.png)

Control Panel in lower left:

![Control Panel in lower left](i/win-8.1-nic2-2.png)

View network status and tasks:

![View network status and tasks](i/win-8.1-nic2-3.png)

Ethernet 2 (double click):

![Ethernet 2 (double click)](i/win-8.1-nic2-4.png)

Properties (button):

![Properties (button))](i/win-8.1-nic2-5.png)

Internet Protocol Version 4 (TCP/IPv4) (double click description):

![Internet Protocol Version 4 (TCP/IPv4) (double click description)](i/win-8.1-nic2-6.png)

Use the following IP address (check):

```
IP address: 10.10.10
Subnet mask: 255.255.255.0
```

Also check "Use the following DNS server addresses.

![Use the following IP address](i/win-8.1-nic2-7.png)

Ta Da! You can connect to another vagrant box on 10.10.10.20 (z20.bivio.biz):

![Connected to z20.bivio.biz, PetShop App](i/win-8.1-nic2-8.png)

## Fixing VirtualBox Guest Additions

You might get the error message you can't load "guest additions".  vboxvfs isn't loading so you need to
reload the guest additions on the VM.  Here's what you do:

On your the host, run this command. It will update the kernel, reload, and then apply latest guest additions:

```
curl https://raw.githubusercontent.com/radiasoft/devops/master/bin/fixup-docker.sh | sh
```

## Reassociating Vagrant with VirtualBox VM

Sometimes vagrant screws up and deletes the files in `.vagrant` in the vagrant instance directory. The VM
is still there in VirtualBox, you just have to reattach it.

It wasn't too hard to figure out if the machine is still there. Do a netstat -an and look for
listening on ports like 2222 (and up). You can ssh manually to it:

```
ssh vagrant@127.0.0.1 -p 2224 -o Compression=yes -o DSAAuthentication=yes -o LogLevel=FATAL -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -o IdentitiesOnly=yes -i /Users/nagler/.vagrant.d/insecure_private_key
```

You can find your lost VM with VBoxManage, too:

```
VBoxManage list vms
```

This list is in order of creation. Make sure you pick the first one, because `vagrant up` (which
probably destroyed your `.vagrant` directory) may have added a new entry. Here's an example entry:

```
"bdev_default_1413228406337_54539" {47d5386a-2004-40f5-859c-13ff9945f012}
```

The key bits are the `id` which is `47d5386a-2004-40f5-859c-13ff9945f012` and the first ten digits in the box
name (`1413228406`) are used by Vagrant.

You are then going to have to edit `~/.vagrant.d/data/machine-index/index`.
This JSON file contains "index_uuid" values. Here's the entry for the lost machine:

```
"2e88f6eed0f94ba49e9c95d0426f7895": {
  "local_data_path":"/Users/nagler/vagrant/bdev/.vagrant",
  "name":"default",
  "provider":"virtualbox",
  "state":"running",
  "vagrantfile_name":null,
  "vagrantfile_path":"/Users/nagler/vagrant/bdev",
  "updated_at":null,
  "extra_data": {
    "box": {
      "name":"bivio-centos6",
      "provider":"virtualbox",
      "version":"0"
    }
  }
}
```

If there is no such entry, you can just create a long number for the `index_uuid` (see below) and create the
entry. However, it's likely the entry is there, because vagrant wrote over it. You can use the uuid that's in
there.

The `index_uuid` that Vagrant creates is 2e88f6eed0f94ba49e9c95d0426f7895 in this example.

If your machine is still running, you'll need to update this file to change `state` to `running`. You can
tell if a machine is running by:

```
VBoxManage list runningvms
```

You now need to create the files in `.vagrant/machines/default/virtualbox/`. With the above example data,
here's the script:

```
cd ~vagrant/bdev/.vagrant/machines/default/virtualbox
echo -n 47d5386a-2004-40f5-859c-13ff9945f012 > id
echo -n 1413228406 > action_set_name
echo -n 1.5:47d5386a-2004-40f5-859c-13ff9945f012 > action_provision
echo -n 2e88f6eed0f94ba49e9c95d0426f7895 > index_uuid
```

You should now be able to see the status:

```
cd ~vagrant/bdev
vagrant status
```

## Resize Windows 8 Disk

Resize the VBox disk:

```
cd '/Users/nagler/VirtualBox VMs/Win8.1'
VBoxManage modifyhd Win\ 8.1.vdi --resize 51200
```

"Dynamic" disks are not dynamic in that sense. They just allocate blocks for the guest on the host lazily.
There doesn't seem to be a performance difference between static and dynamic disks even though some
people say there are.

On Windows, press "Right Windows Key + R" and enter `diskmgmt.msc`. Right click on the main Windows partition (NTFS), select `Extend Volume`, and accept the defaults for the rest of the wizard items.

### Upgrading VirtualBox 5 and NetworkManager

Not sure what's going on yet (robnagler):

```text
Ignoring connection 'System eth1' / device 'eth1' due to NM_CONTROLLED=no.
```

https://github.com/openshift/training/issues/193

Manually starting `ifup eth1` works.

## Mac OS X with Thunderbolt Display

Turn off audio if you have a Thunderbolt Display, e.g.

```ruby
  config.vm.provider "virtualbox" do |vb|
    vb.customize ["modifyvm", :id, "--audio", "none"]
  end
```


See how to do this after the fact [from the command line](https://github.com/radiasoft/devops/wiki/Mac-OS-X#virtualbox-crashing).

## Troubleshooting

### MacOS Catalina

If you upgrade to Catalina you may see this problem:
```
vagrant up
...
==> default: Mounting NFS shared folders...
The following SSH command responded with a non-zero exit status.
Vagrant assumes that this means the command failed!

mount -o vers=3,udp,rw,vers=3,tcp,nolock,fsc,actimeo=2 xxx.xxx.xxx.xxx:<Mac folder> <VM directory>
...
Stderr from the command:
mount.nfs: access denied by server while mounting xxx.xxx.xxx.xxx:<Mac folder>
```
Afterward vagrant will be up, but the shared folder not mounted.

To fix, take the following steps:
1. ```vagrant halt```
2. Update MacOS, [VirtualBox](https://www.virtualbox.org/wiki/Downloads), and [vagrant](https://www.vagrantup.com/downloads.html) to the latest versions if needed
3. Update guest additions: ```vagrant plugin install vagrant-vbguest```
4. Follow the steps from the accepted answer [here](https://stackoverflow.com/questions/56959305/vagrant-failing-on-mounting-nfs-due-to-macos-catalina-beta-update)  (edit ```/etc/exports``` however you like, no need to use ```nano``` of course)
5. ```vagrant up```

The shared folder should mount successfully.  You can remove ```nsfd``` from Full Disk Access afterward.

[This thread](https://github.com/hashicorp/vagrant/issues/8704) contains other workarounds.

(The origin of all this is a change to the file system; see [here](https://apple.stackexchange.com/questions/367158/whats-system-volumes-data))
