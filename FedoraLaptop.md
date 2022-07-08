## USB boot disk

We have hundreds of USB flash drives in the storage closet.

On your Mac (assumes Fedora 36

```sh
curl -L -O https://download.fedoraproject.org/pub/fedora/linux/releases/36/Everything/x86_64/iso/Fedora-Everything-netinst-x86_64-36-1.5.iso
diskutil eraseDisk FAT32 FEDORA36 MBRFormat /dev/disk2
diskutil unmountDisk /dev/disk2
sudo dd if=Fedora-Everything-netinst-x86_64-36-1.5.iso of=/dev/rdisk2 bs=1m
diskutil eject /dev/disk2
```
