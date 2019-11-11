## The following procedure has not been confirmed to work yet. See notes to find out why.
### Bootloader Unlock

This procedure outlines how a bootloader lock should be done.

**NOTE:** As of current, the last part will fail because the volume buttons are not mapped properly in Fastboot and Recovery according to our first tester. We do not know if this is a one-off or if this happens to every X18. If this issue does not occur for you, please contact us about it in the #powkiddy-x18 channel of the Retro Game Handhelds Discord server. 

**IMPORTANT: Bootloader unlocking will erase all of your personal data on your device, back up important data before starting.**

**Utilities required:** <br>
* PC: [ADB/Fastboot Platform Tools](https://romprovider.com/2017/08/download-latest-adb-fastboot-tools/)
* PC: [MTK Drivers](https://androidmtk.com/download-mtk-usb-all-drivers)

**Procedure:**<br>
1. Go to Settings on your Powkiddy X18.
2. Go to About.
3. Keep tapping "Build Number" until it says that development settings have been enabled.
4. Go into Development Settings and enable the following:
- USB Debugging
- OEM Bootloader Unlocking
5. Go onto your computer and install the MTK Drivers and ADB/Fastboot Platform Tools.
6. Go into a cmd and type in the following command "adb reboot bootloader"
7. It should have put you in fastboot mode.
8. In a cmd on your computer, type "fastboot oem unlock". It should pull up a screen on the X18 asking to push volume up to proceed, or volume down to cancel. Proceeding will cause your device to be factory reset. However, in our tester's experience, volume up registers as cancel, and all of the other buttons do nothing. But, you can still attempt it. 
Tips for the volume button: Try to either continuously spam the volume up or hold it down for as long as possible. 
If it does not work, you can also try "fastboot flashing unlock" to see if it makes any difference.