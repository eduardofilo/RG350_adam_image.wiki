**IMPORTANT NOTE**: It is highly recommended not to flash directly on the same card where we had the previous installation. Doing it on a different card and keeping it for a while, we can always recover a file that we miss (such as a savestate).

## Fresh installation

1. Download the dump file from the [releases section of this repository](https://github.com/eduardofilo/RG350_adam_image/releases/latest) corresponding to your device:
    * **adam_vX.X.img.xz**: RG280V, RG280M, RG350/P, RG350M, PocketGo2 v2, RG300X
    * **adam_vX.X_PGv1.img.xz**: PocketGo2 v1, GCW-Zero
2. Flash the file (`img.xz`) without decompressing with [Balena Etcher](https://www.balena.io/etcher/) on a microSD card of at least 4GB.
3. Mount the microSD in a computer. If we just flashed it, depending on the operating system, it may be necessary to remove it from the reader and reinsert it. In Windows, one of the two partitions containing the card will be mounted and the other will give an error. The error is normal since the second partition is Linux type.
4. Place the kernel suitable to the console model. This can be done in several ways depending on the PC operating system.

### Windows

1. Open the `select_kernel.bat` script on the partition mounted correctly, by double clicking on it.

    ![Win selector script](images/win_selector_script.png)

2. A console will appear where we will have to type the number corresponding to our console model from the list.

    ![Win selector script 2](images/win_selector_script2.png)

3. Press Return and, when prompted, eject the card safely.

    ![Win selector script 3](images/win_selector_script3.png)

### Linux

For the following procedure to work, the `dialog` program must be installed in the distribution (`sudo apt install dialog` in Debian and derivatives for example).

1. Open a terminal and change the current directory to the path corresponding to partition 1 of the card (we can find out the mount point on our system with the `df` command). From that directory run the command `bash select_kernel.sh`.

    ![Linux selector script](images/linux_selector_script.png)

2. A dialog will appear inviting us to select our console model with the cursor keys.

    ![Linux selector script 2](images/linux_selector_script2.png)

3. Press Return and, when prompted, eject the card safely.

    ![Linux selector script 3](images/linux_selector_script3.png)

### Any system

There is a third method valid for any operating system (Windows, Linux, Mac). The idea is to view partition 1 of the card with a file explorer and manually copy the two files in the directory corresponding to our console model to the root of that partition. Being a FAT32 partition, there should be no problem accessing the files from any system. Click on the following thumbnail to see a small video.

[![See video](https://img.youtube.com/vi/CQSBWOTO2zc/hqdefault.jpg)](https://www.youtube.com/watch?v=CQSBWOTO2zc "See video")

At this point, the card will be ready to work on the console model that we have selected in the previous procedure. If we have not already done yet, we will safely eject it from the PC and insert the card into the console slot marked with INT.

The above procedure can be repeated to change to another console model at any time. That is, the image is compatible with the four supported console models, so the same card will serve us for several machines.

Partition 2 contained in the image file has about 3.5GB (so it can be flashed without problems on cards with a capacity of 4GB or greater). In this version of the image, this partition will not auto expand to fill the available space on the card. If you want to do it (although it is not necessary since the heavy contents go on the EXT card), it can be done with the [DiskGenius](https://www.diskgenius.com/) utilities for Windows or [GParted](https://gparted.org/) for Linux.

In the first part of this video from [Retro Game Corps](https://www.youtube.com/channel/UCoZQiN0o7f36H7PaW4fVhFw) we can see the installation process:

[![See video](https://img.youtube.com/vi/kdIdiQ-dO_Y/hqdefault.jpg)](https://www.youtube.com/watch?v=kdIdiQ-dO_Y "See video")

## How to flash on GCW Zero

Guide by [@ValdikSS](https://github.com/ValdikSS).

You need Linux for that.

1. Download latest [PGv1 Release Image](https://github.com/eduardofilo/RG350_adam_image/releases)
2. Unpack xz: `xz -d adam_v2.1_PGv1.img.xz`, you'll have `adam_v2.1_PGv1.img` in the same directory
3. Split image into MBR, bootloader, system partition, data partition:
    - `dd if=adam_v2.1_PGv1.img bs=512 count=1 of=mbr.bin`
    - `dd if=adam_v2.1_PGv1.img bs=512 skip=1 count=30 of=bootloader.bin`
    - `sudo losetup --show -Pf adam_v2.1_PGv1.img`
    - `mkdir m && mount /dev/loopXp1 m`, where `X` is the device number from the previous `losetup` step
    - `sudo mv m/gcw0/* m/` - this will copy gcw0 kernel to the root of system partition
    - `sudo umount m && sync`
    - `sudo cat /dev/loopXp1 > system.bin`, where `X` is the device number from the previous `losetup` step
    - `sudo cat /dev/loopXp2 > data.bin`, where `X` is the device number from the `losetup` step
    - `sudo losetup -d /dev/loopX`, where `X` is the device number from the `losetup` step
4. Git clone [Ingenic-boot](https://github.com/gcwnow/ingenic-boot)
5. Apply the following patch or it won't compile:  
```diff
diff --git a/source/stage2_cmd_tool/stage2.h b/source/stage2_cmd_tool/stage2.h
index 54e6ce6..52b9caa 100644
--- a/source/stage2_cmd_tool/stage2.h
+++ b/source/stage2_cmd_tool/stage2.h
@@ -148,4 +148,11 @@ enum OPTION
 
 /*-------------------------------------------------------------------------*/
 
+int sd_card_init(struct ingenic_dev *ingenic_dev);
+
+int sd_card_program(struct ingenic_dev *ingenic_dev, unsigned int addr,
+                    const char *file_path, int check);
+
+int usb_ingenic_nand_ops(struct ingenic_dev *ingenic_dev, int ops);
+
 #endif /*__STAGE2_CMD_TOOL_H__ */
```
6. `make`
7. Press SELECT+POWER on the GCW Zero
8. Connect GCW Zero to the PC via USB
9. Run `sudo ./ingenic-boot --mbr mbr.bin --boot bootloader.bin --system system.bin --data data.bin`

It takes quite some time (around 15 minutes). New firmware would be booted automatically.

## Upgrade to v1.4.2

If you have been using the console with the previous version of the image, surely we are interested in saving the savestates of the games we have played and some personal settings. So, **BEFORE** flashing the latest version of the image, some of these things should be backed up. To facilitate this task, the `Py Backup` application can be used, which is described [here](https://github.com/eduardofilo/RG350_py_backup/blob/master/README.md) and comes preconfigured with the most important files that should be periodically backed up.

The following video shows the complete update process. **IMPORTANT**: Steps 1 to 6 of the video will only be necessary if the release that we are going to install includes an improved configuration for Py Backup among its files (`config.ini`).

[![See video](https://img.youtube.com/vi/Qih9NzvCCHg/hqdefault.jpg)](https://www.youtube.com/watch?v=Qih9NzvCCHg "See video")

## Upgrade from v2.0

The v2.0 contains an important change to facilitate upgrading to future versions. RetroArch savestates and standalone emulators that support them will now be stored on the external card, so they will not be lost when flashing the internal card with a new version of the image. The configuration files however have been kept on the internal card as they are part of the design of the image. Advanced users who make modifications to these configurations can still use Py Backup to backup/restore them.

To facilitate the special migration between the 1.x and 2.x branchs of the image, a small utility has been created that copies all the savestates to the new directory structure of the external card that will keep them from now on. SimpleMenu favorites and settings made at the ROM level of the emulator chosen to run them are also copied. The utility is the `adam_v2.0_migrator.opk` file which is included in the v2.0 release files. The following video shows how to install and use this utility.

[![See video](https://img.youtube.com/vi/lMnhQhVmzKs/hqdefault.jpg)](https://www.youtube.com/watch?v=lMnhQhVmzKs "See video")

Once used, delete the `adam_v2.0_migrator.opk` OPK as it will no longer be needed.