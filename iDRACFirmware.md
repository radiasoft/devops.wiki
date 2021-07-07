# Dell Remote Access Controller Firmware Update

## Updating the firmware via racadm

[from Luke Luo](http://lukeluo.blogspot.com/2015/04/dell-r720-idrac7-firmware-update.html):

* Get the firmware update (EXE)
* unzip idrac-2.65.65.65_A00.exe payload/firmimg.d7
* mv payload /srv/tftp/idrac7-2.65
* chgrp -R nobody /srv/tftp/idrac7-2.65
* chmod -R a+r /srv/tftp/idrac7-2.65
* ssh HOST racadm fwupdate -g -u -a TFTP-SERVER -d /idrac7-2.65

The trick is that the file is always `firmimg.d7`.

## You can update the firmware via the GUI.

### Updating iDRAC Firmware itself

![Step 1](i/dell-idrac-update-1.png)

![Step 2](i/dell-idrac-update-2.png)

![Step 3](i/dell-idrac-update-3.png)

![Step 4](i/dell-idrac-update-4.png)

![Step 5](i/dell-idrac-update-5.png)

### Updating NIC, RAID, etc.

![Step 1](i/dell-firmware-update-1.png)

![Step 2](i/dell-firmware-update-2.png)

![Step 3](i/dell-firmware-update-3.png)

![Step 4](i/dell-firmware-update-4.png)

![Step 5](i/dell-firmware-update-5.png)
