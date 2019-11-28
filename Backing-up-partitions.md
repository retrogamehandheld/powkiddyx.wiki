# Backing Up Partitions

## The files made by the guide should not be shared unless you know what you are doing. They contain device specific info, such as the Serial Number. It's highly recommended to not share proinfo, because it's believed to have the Serial Number.

**Utilities Required:**
- Device:*32GB or above sized Micro SD card*
- PC: [ADB/Fastboot Platform Tools](https://romprovider.com/2017/08/download-latest-adb-fastboot-tools/)
- PC: [MTK Drivers](https://androidmtk.com/download-mtk-usb-all-drivers)
- PC: [Download the release from here (under current version) and extract it](https://forum.xda-developers.com/android/development/amazing-temp-root-mediatek-armv8-t3922213)

(Note: you should already have USB Debugging turned on)

1. Follow this guide first [Mtk-su](https://forum.xda-developers.com/android/development/amazing-temp-root-mediatek-armv8-t3922213)
2. After you have temporary root from that guide, you should already be in an ADB Shell (indicated by a window with # in it)
3. Type in `ls /` and if you followed the mtk-su guide properly, it should not give any permission denied errors.
4. Make sure you have your micro SD card in the device and that it works properly.
5. Execute all of the following commands (Note, some may take really long (particularly the ones for the custom, system, and userdata partitions)
- `dd if=/dev/block/platform/mtk-msdc.0/11230000.MSDC0/by-name/boot of=/storage/sdcard1/boot.img`
- `dd if=/dev/block/platform/mtk-msdc.0/11230000.MSDC0/by-name/cache of=/storage/sdcard1/cache.img`
- `dd if=/dev/block/platform/mtk-msdc.0/11230000.MSDC0/by-name/custom of=/storage/sdcard1/custom.img`
- `dd if=/dev/block/platform/mtk-msdc.0/11230000.MSDC0/by-name/dkb of=/storage/sdcard1/dkb.img`
- `dd if=/dev/block/platform/mtk-msdc.0/11230000.MSDC0/by-name/expdb of=/storage/sdcard1/expdb.img`
- `dd if=/dev/block/platform/mtk-msdc.0/11230000.MSDC0/by-name/flashinfo of=/storage/sdcard1/flashinfo.img`
- `dd if=/dev/block/platform/mtk-msdc.0/11230000.MSDC0/by-name/frp of=/storage/sdcard1/frp.img`
- `dd if=/dev/block/platform/mtk-msdc.0/11230000.MSDC0/by-name/kb of=/storage/sdcard1/kb.img`
- `dd if=/dev/block/platform/mtk-msdc.0/11230000.MSDC0/by-name/lk of=/storage/sdcard1/lk.img`
- `dd if=/dev/block/platform/mtk-msdc.0/11230000.MSDC0/by-name/logo of=/storage/sdcard1/logo.img`
- `dd if=/dev/block/platform/mtk-msdc.0/11230000.MSDC0/by-name/metadata of=/storage/sdcard1/metadata.img`
- `dd if=/dev/block/platform/mtk-msdc.0/11230000.MSDC0/by-name/nvram of=/storage/sdcard1/nvram.img`
- `dd if=/dev/block/platform/mtk-msdc.0/11230000.MSDC0/by-name/para of=/storage/sdcard1/para.img`
- `dd if=/dev/block/platform/mtk-msdc.0/11230000.MSDC0/by-name/persist of=/storage/sdcard1/persist.img`
- `dd if=/dev/block/platform/mtk-msdc.0/11230000.MSDC0/by-name/proinfo of=/storage/sdcard1/proinfo.img`
- `dd if=/dev/block/platform/mtk-msdc.0/11230000.MSDC0/by-name/protect1 of=/storage/sdcard1/protect1.img`
- `dd if=/dev/block/platform/mtk-msdc.0/11230000.MSDC0/by-name/protect2 of=/storage/sdcard1/protect2.img`
- `dd if=/dev/block/platform/mtk-msdc.0/11230000.MSDC0/by-name/recovery of=/storage/sdcard1/recovery.img`
- `dd if=/dev/block/platform/mtk-msdc.0/11230000.MSDC0/by-name/seccfg of=/storage/sdcard1/seccfg.img`
- `dd if=/dev/block/platform/mtk-msdc.0/11230000.MSDC0/by-name/secro of=/storage/sdcard1/secro.img`
- `dd if=/dev/block/platform/mtk-msdc.0/11230000.MSDC0/by-name/system of=/storage/sdcard1/system.img`
- `dd if=/dev/block/platform/mtk-msdc.0/11230000.MSDC0/by-name/tee1 of=/storage/sdcard1/tee1.img`
- `dd if=/dev/block/platform/mtk-msdc.0/11230000.MSDC0/by-name/tee2 of=/storage/sdcard1/tee2.img`
- `dd if=/dev/block/platform/mtk-msdc.0/11230000.MSDC0/by-name/userdata of=/storage/sdcard1/userdata.img`
6. After running all of those commands successfully, type in "exit" in the adb shell, unplug your Powkiddy X18 from your computer, and safely eject your micro SD card (the easiest way would be to turn off the device and then remove the micro SD card).
7. Plug in the micro SD to your computer. You should see all of the different partitions made using this guide on the SD. 
8. Copy all of the files off of the micro SD to a folder somewhere safe. It is recommended to compress the files using a program such as 7-zip to make it into a .zip or .7z file as a lot of space is saved by doing that (likely a few GBs)
9. Keep your backed up partitions in multiple safe places as they are your tool to unbrick your device if you mess up anywhere along the line.

Once you have all of these partitions backed up, you are prepared to continue on installing a custom rom (see guide linked): [Installing Manufacturer Clean-ish Rom](https://github.com/retrogamehandheld/powkiddyx18/wiki/Installing-Manufacturer-Clean-ish-Rom)