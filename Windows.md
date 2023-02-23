# Windows Notes

### Recovering Windows (ex from a laptop that was converted to Linux) on Dell
1. On boot press F12 to enter the one-time boot sequence
2. Use the Dell OS Support Recovery Assist
3. This can be done over Wi-Fi. The network you connect to must not have any spaces in the password. There could be other invalid special characters.
4. If this completes you're done! If not read on...
5. Try changing from RAID to AHCI.
6. Try the Dell OS Support Recovery Assist again. GOTO 1
7. Create a Windows install USB key. I've had the best luck doing this from a Windows computer. https://support.microsoft.com/en-us/windows/create-a-recovery-drive-abb4691b-5324-6d4a-8766-73fab304c246#WindowsVersion=Windows_11
8. Enter the one-time boot sequence and boot from the USB.
9. In the installation drive selection step delete all existing drives. Don't finish the install. GOTO step 1.
10. If none of that worked you're on your own:/ In bocca al lupo!
