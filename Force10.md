# Dell Force10 MXL

FTOS

https://niktips.wordpress.com/2016/07/03/dell-force10-part-1-initial-configuration/


spanning tree: It’s a good practice to enable STP as a safeguard mechanism from such configuration errors.
https://niktips.wordpress.com/2012/07/16/spanning-tree-protocol-overview/


Flow control: To avoid dropped packets on 10Gb switch ports at times of potential heavy utilization it is also a best practice to as a minimum enable bi-directional Flow Control on the storage array ports.

Dell's SupportAssist helps to automatically open Dell service tickets if there is a switch fault.

How to upgrade: https://niktips.wordpress.com/2015/03/19/force10-mxl-firmware-upgrade/

Jump frames: dont' bother https://niktips.wordpress.com/2012/03/27/jumbo-frames-justified/

Stacking http://humairahmed.com/blog/?p=5857
My setup on the MXL blade in slot A2 is the same ast that of the MXL in slot A1. On the MXL in slot A1, I set its priority to 12 and set its ‘fortyGigE 0/33′ port to a stacking port and reload. On the MXL in slot A2, I set its priority to 11 and set its ‘fortyGigE 0/33′ port to a stacking port and reload. The switch set to a higher priority becomes the management switch for the stack and the other switch becomes standby. T

I will always prefer VLT over stacking if it meets customer requirements. In many designs I’ve recommended and helped create for customers, it’s been a while since I created a design where I had to incorporate stacking. However, there is nothing wrong with using stacking and some customers prefer it as they find it more familiar, or they already have a standard architecture that they continually replicate and want to stick to.


Getting started guide

p9 To change a port from 4x10GbEto40GbEmodeofoperation,entertheno stack-unit port portmode quad command.
Dell(conf)# no stack-unit unit-number port port-number portmode quad
Valid values for slot 0: 41 or 45; for slot 1: 49 or 53 (refer to Port Numbering).

Save the configuration and reload the switch.
Dell# write memory Dell# reload
