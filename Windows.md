# Windows Notes

### Recovering Windows (ex from a laptop that was converted to Linux) on Dell
1. On boot press F12 to enter the one-time boot sequence
2. Use the Dell OS Support Recovery Assist
3. This can be done over Wi-Fi. The network you connect to must not have any spaces in the password. There could be other invalid special characters.
4. If this completes you're done! If not read on...
5. Try changing from RAID to AHCI.
6. GOTO 1
7. Create a Windows install USB key. I've had the best luck doing this from a Windows computer. https://support.microsoft.com/en-us/windows/create-a-recovery-drive-abb4691b-5324-6d4a-8766-73fab304c246#WindowsVersion=Windows_11
8. Enter the one-time boot sequence and boot from the USB.
9. In the installation drive selection step delete all existing drives. Don't finish the install. GOTO step 1.
10. If none of that worked you're on your own:/ In bocca al lupo!


### Skipping Windows Account Creation
Windows tries to force you to sign in or create a Windows account on first login. To circumvent
1. On screen that says "Let's get connected to your network" enter shift+F10 to open a command prompt
2. Enter `OOBE\BYPASSNRO`. Windows will reboot.
3. On boot you will go back to the "Let's get connected to your network" screen. Except this time there will be a "I don't have internet" option. Select this.

In the event that you connected to your network and got to the Windows Account Creation screen
1. Enter shift+F10 to open a command prompt
2. Enter `netsh wlan disconnect`
3. Reboot
4. Do the `OOBE\BYPASSNRO` flow above.

### Encryption
https://support.microsoft.com/en-us/windows/turn-on-device-encryption-0c453637-bc88-5f74-5105-741561aae838
