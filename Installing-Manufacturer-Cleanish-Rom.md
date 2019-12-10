# Before starting this guide you must complete this guide first
Finish this guide before starting.
1. [Backing up Partitions](https://github.com/retrogamehandheld/powkiddyx18/wiki/Backing-up-partitions)

Please note that this ROM is called "Clean-Ish" because it came from the manufacturer, and while it's noticeably less bloated than the stock PowKiddy ROM, and has Play Store, it may not be 100% clean to some people's standards. It's still a dramatic improvement. 

## Make sure you have a good, solid, stable USB cable for the entirety of this process. If your USB cable, or USB port, is at all unreliable, switch to a different one before starting. 

### Note that on linux systems, modemmanager conflicts with linux version of SPFlash. Uninstall it using `sudo apt uninstall modemmanager` , and after finishing this guide, reinstall using `sudo apt install modemmanager` .

# Install
1. Download the Clean-Ish ROM files from here: [Clean-Ish ROM](https://drive.google.com/file/d/1GKkg4jEMhNsHw104w4s2Tsb_j7uw8vNZ/view)
2. Extract the files, and make sure you have a scatter file present.
3. Open up your SPFlash Tool, and open the scatter file you just unzipped. Make sure all the entries listed have a file selected.
4. **_unplug your device_**
5. In SP Flash Tools, select Firmware Upgrade, and Download
6. NOW, plug in your device
7. When the flash is completed, unplug your device and reboot
8. This reboot step should take a long while. You should see an animated version of the logo on the back of the screen while it's working. 
9. Eventually you'll boot to the OS. Immediately shut down.
10. Go back to SP Flash Tools, unselect everything, and change the boot image file to the one located in the Rooted Boot subfolder of your ZIP file (magisk_patched.img)
11. Download this file to your device (do not use firmware upgrade this time)
12. Disconnect your device and reboot
13. (Optional) when your device comes back up, install magisk manager from the Magisk website
14. (Optional, requires 13 too) Install link2sd and remove adups. Look for FOTA in system applications and uninstall it. To completely remove this, also do this: in shell, run `adb shell` then `su` to get root, then finally `pm uninstall com.adups.fota` to remove all trace, but second part can't run without app removed.