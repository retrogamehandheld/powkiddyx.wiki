**This guide does not work as of now because we have not been given the fixed lk**

**You still can flash Clean-ish rom without this. This is for making TWRP or such.**

This procedure outlines how a bootloader lock should be done.

**IMPORTANT: Bootloader unlocking will erase all of your personal data on your device, back up important data before starting.**

**MEGA IMPORTANT: This guide does not work as of now because we have not been given the fixed lk, however this will work once we have it**

**Utilities required:** <br>
* PC: [ADB/Fastboot Platform Tools](https://romprovider.com/2017/08/download-latest-adb-fastboot-tools/)
* PC: [SP Flash Tool](https://spflashtool.com/download/)
* PC: [Powkiddy Scatter File](https://raw.githubusercontent.com/retrogamehandheld/powkiddyx18/master/MT8163_Android_scatter.txt)
* PC: [MTK Drivers](https://androidmtk.com/download-mtk-usb-all-drivers)
* PC: [LK image]()

**Procedure:**<br>
1. Go to Settings on your Powkiddy X18.
2. Go to About.
3. Keep tapping "Build Number" until it says that development settings have been enabled.
4. Go into Development Settings and enable the following:
- USB Debugging
- OEM Bootloader Unlocking
5. Go onto your computer and install the MTK Drivers, SP Flash Tool and ADB/Fastboot Platform Tools.
6. Turn off your Powkiddy X18 
7. Open up SP Tool Flash 
8. Choose the downloaded scatter file
9. It should list a lot of partitions
10. On the blank space beside lk under where it says "location", click that and navigate to the downloaded lk file. (reference picture below)
![(Image unable to be displayed)](https://raw.githubusercontent.com/retrogamehandheld/powkiddyx18/master/images/selectlk.png)
11. Make sure SP Tool Flash says download only, and click download
12. After clicking download, plug in your Powkiddy X18 **while still turned off**
13. It should for a second say "Downloading DA" and then it'll move onto flashing.
14. After flashing has finished, indicated a green check mark at the middle of the screen in SP Flash Tool, close out of SP Flash Tool, unplug your Powkiddy X18, and turn on your Powkiddy X18.
15. Once the Powkiddy X18 has powered on, go into a cmd and type in the following command "adb reboot bootloader"
16. It should have put you in fastboot mode.
17. In a cmd on your computer, type "fastboot oem unlock". It should pull up a screen on the X18 asking to push volume up to proceed, or volume down to cancel. Proceeding will cause your device to be factory reset. Confirm with volume up if you want to be able to proceed with future development for the device, such as custom roms and installing Play Store. Confirming will also likely void any warranty with Powkiddy, which you likely don't have anyway.
Tips for the volume button: Try to either continuously spam the volume up or hold it down for as long as possible. 