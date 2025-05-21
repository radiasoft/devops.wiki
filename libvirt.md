### virsh commands

Remove a virtual machine after Vagrant has destroyed it:

```sh
virsh undefine --domain vm_devbox_someuser_default --remove-all-storage
```

Remove a qcow2 file:

```sh
virsh vol-delete --pool default generic-VAGRANTSLASH-fedora36_vagrant_box_image_4.3.12_box.img
```

Other commands:

```py
virsh pool-list
virsh vol-list default
virsh domblklist vm_devbox_someuser_default
```



