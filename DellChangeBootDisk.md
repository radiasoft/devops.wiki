# Selecting a Boot Disk

On the H310 controller (at least), the boot disk must be selected
manually.  There doesn't seem to be a way to handle it
automatically. They want you to use their RAID configuration, but we
want to use JBOD/mdadm so that we are not locked in to a single
vendor/controller.

# BIOS Setup

![Step 1: BIOS Device Settings](i/DellChangeBootDisk-1-select-device-settings.png)
![Step 2: PERC RAID Settings](i/DellChangeBootDisk-2-select-perc.png)
![Step 3: Select Physical Disks](i/DellChangeBootDisk-3-select-physical-disks.png)
![Step 4: Select the disk](i/DellChangeBootDisk-4-select-disk.png)
![Step 5: Disk is Selected](i/DellChangeBootDisk-5-disk-selected.png)
![Step 6: Make Bootable](i/DellChangeBootDisk-6-make-bootable.png)
![Step 7: Confirm Bootable](i/DellChangeBootDisk-7-bootable-confirm.png)
