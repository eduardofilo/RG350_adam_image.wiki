## Upgrade

If you have been using the console with the previous version of the image, surely we are interested in saving the savestates of the games we have played and some personal settings. So, **BEFORE** flashing the latest version of the image, some of these things should be backed up. To facilitate this task, the `Py Backup` application can be used, which is described [here](https://github.com/eduardofilo/RG350_py_backup/blob/master/README.md) and comes preconfigured with the most important files that should be periodically backed up.

The following video shows the complete update process. **IMPORTANT**: Steps 1 to 6 of the video will only be necessary if the release that we are going to install includes an improved configuration for Py Backup among its files (`config.ini`).

[![See video](https://img.youtube.com/vi/Qih9NzvCCHg/hqdefault.jpg)](https://www.youtube.com/watch?v=Qih9NzvCCHg "See video")

**IMPORTANT NOTE**: It is highly recommended not to flash directly on the same card where we had the previous installation. Doing it on a different card and keeping it for a while, we can always recover a file that we miss (such as a savestate).

**IMPORTANT WARNING**: Due to changes in the internal format of the files stored in `rom_preferences` and `favorites.sav` in version 11 of SimpleMenu installed from image 1.3, the backup copies of these files from a previous version should not be restored. The `rom_preferences` actually have not changed the internal format of the files but does their location. Before they were all in the root of that same directory and now they go in subdirectories with the name of the corresponding system. Therefore, with a little attention, a backup of these files could be used, but it would be necessary to do the restoration manually or move the files to the directories where SimpleMenu is now going to look for them.

## Fresh installation

1. Download the dump file from the [releases section of this repository](https://github.com/eduardofilo/RG350_adam_image/releases/latest).
2. Flash the file (`img.xz`) without decompressing with [Balena Etcher](https://www.balena.io/etcher/) on a microSD card of at least 4GB.
3. Mount the microSD in a computer. If we just flashed it, depending on the operating system, it may be necessary to remove it from the reader and reinsert it. In Windows, one of the two partitions containing the card will be mounted and the other will give an error. The error is normal since the second partition is Linux type.
4. Place the kernel suitable to the console model. This can be done in several ways depending on the PC operating system.

#### Windows

1. Open the `select_kernel.bat` script on the partition mounted correctly, by double clicking on it.

    ![Win selector script](images/win_selector_script.png)

2. A console will appear where we will have to type the number corresponding to our console model from the list.

    ![Win selector script 2](images/win_selector_script2.png)

3. Press Return and, when prompted, eject the card safely.

    ![Win selector script 3](images/win_selector_script3.png)

#### Linux

1. Open a terminal and change the current directory to the path corresponding to partition 1 of the card (we can find out the mount point on our system with the `df` command). From that directory run the command `bash select_kernel.sh`.

    ![Linux selector script](images/linux_selector_script.png)

2. A dialog will appear inviting us to select our console model with the cursor keys.

    ![Linux selector script 2](images/linux_selector_script2.png)

3. Press Return and, when prompted, eject the card safely.

    ![Linux selector script 3](images/linux_selector_script3.png)

#### Any system

There is a third method valid for any operating system (Windows, Linux, Mac). The idea is to view partition 1 of the card with a file explorer and manually copy the two files in the directory corresponding to our console model to the root of that partition. Being a FAT32 partition, there should be no problem accessing the files from any system. Click on the following thumbnail to see a small video.

[![See video](https://img.youtube.com/vi/CQSBWOTO2zc/hqdefault.jpg)](https://www.youtube.com/watch?v=CQSBWOTO2zc "See video")

At this point, the card will be ready to work on the console model that we have selected in the previous procedure. If we have not already done yet, we will safely eject it from the PC and insert the card into the console slot marked with INT.

The above procedure can be repeated to change to another console model at any time. That is, the image is compatible with the four supported console models, so the same card will serve us for several machines.

Partition 2 contained in the image file has about 3.5GB (so it can be flashed without problems on cards with a capacity of 4GB or greater). In this version of the image, this partition will not auto expand to fill the available space on the card. If you want to do it (although it is not necessary since the heavy contents go on the EXT card), it can be done with the [DiskGenius](https://www.diskgenius.com/) utilities for Windows or [GParted](https://gparted.org/) for Linux.

In the first part of this video from [Retro Game Corps](https://www.youtube.com/channel/UCoZQiN0o7f36H7PaW4fVhFw) we can see the installation process:

[![See video](https://img.youtube.com/vi/kdIdiQ-dO_Y/hqdefault.jpg)](https://www.youtube.com/watch?v=kdIdiQ-dO_Y "See video")