# The PowKiddy X18

[Purchase Here, Manufacturer store](https://www.aliexpress.com/item/4000067250334.html)

The PowKiddy X18 is an inexpensive folding Android gaming device with built in controls. Unfortunately it has no Play Store access out of the box, however, this can be alleviated by flashing a clean-type rom provided by the Manufacturer.

## Specs

* Screen: 5.5 Inch IPS, 1280 x 720 (16:9), Touchscreen
* CPU: MediaTek MTK8163
* Cores: 4 x Cortex A53 @ 1.3 GHz (64 bit)
* GPU: Mali T720
* RAM: 2 GB DDR3
* Android version: 7 (Nougat)
* Internal Storage: 16 GB
* External MicroSD slot: Yes
* Battery: 5000 mAh
* Charging Port: MicroUSB

## Warning! The Below Information is still being tested! Warning!
### Danger Will Robinson!

At this time, there is a way to create and flash a pre-rooted boot.img file to the X18, allowing for root access, which can allow heavy modification of the device.  The following information was modified from https://romprovider.com/2019/01/create-pre-rooted-patched-boot-img-magisk/.

**Utilities required:** <br>
* Device: [Magisk manager](https://romprovider.com/2018/12/download-magisk-18-0-magisk-manager-6-1-0/)
* PC: [ADB/Fastboot Platform Tools](https://romprovider.com/2017/08/download-latest-adb-fastboot-tools/)
* PC: [SP Tool](https://spflashtool.com/download/)
* PC: [MTK Drivers](https://androidmtk.com/download-mtk-usb-all-drivers)
* PC: [Scatter File](https://github.com/retrogamehandheld/androids/blob/master/MT8163_Android_scatter.txt)
* Device: [PowKiddy X18 boot.img file](https://github.com/retrogamehandheld/androids/blob/master/boot.img)

**Procedure:**<br>
1. Copy boot.img to your device's storage
2. Install and run Magisk (if prompted to install, say "no thanks.")
3. Select Install > Install > Patch Boot Image File > and select the downloaded boot.img file
4. The patched image will usually be stored in  SDcard/MagiskManager/patched_boot.img ( [.tar])
5. Transfer new boot.img to PC
6. Open SPTool, open Scatter file, install MTK driver
7. Hit Download button, power X18 off, connect to PC
8. After completion, unplug device from PC and reboot. 