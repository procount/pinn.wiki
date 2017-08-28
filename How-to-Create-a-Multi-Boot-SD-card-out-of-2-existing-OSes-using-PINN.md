# How to Create a Multi-Boot SD card out of 2 existing OSes using PINN

## Introduction
These instructions explain how to create a multi-boot SD card for the Raspberry Pi that will enable you to select which OS will be used on boot. The 2 OSes are ones that you have previously installed to 2 separate SD cards and customised to an extent that you don't want to lose those customisations.

These instructions can be used to multi-boot more than 2 OSes, or different OSes than the example ones given here. Just adapt the instructions as necessary.

## Pre-Requisites
- 2 existing uSD cards containing 2 OSes (e.g. Raspbian and Retropie)
- 1 blank uSD card large enough to hold both OSes as a multi-boot SD card
- 1 USB memory stick (or uSD card with USB card reader)
- a USB uSD card reader
- a PC running a version of desktop Linux (Ubuntu assumed)

## Overall Process
The overall process that I will cover will have the following general outline. Each step will be documented along the way.
- Backup the existing OSes
- Make the backups suitable for installation by PINN
- Make a PINN bootable uSD card
- Use PINN to install the OS backups to the multi-boot card.

## Step 1 - Backup existing OSes

The SD cards containing the existing customised OSes need to be backed up in a particluar way in order for PINN to install them. PINN prefers a backup file per partition, which could be a compressed image file, or a compressed tar file. 

An image file is a bit-by-bit backup of the whole of a partition, including any unused space, so it can be a lot bigger than is necessary. Compressing the image afterwards can remove a lot of this unused space to make the file smaller, but it nevertheless requires an SD card at least as big as the original partition size to restore the files to. To avoid this, a common practice is to first resize the partition and its file system to be as small as possible before taking the image. In this way, less of the unused space is recorded in the iage file and it can be restored to a smaller SD card. However, it also requires that after restoration, the file system should be expanded to fill the remaining space of the partition, otherwise it will not be possible to add much more ernativedata or install anymore programs to the partition. Because of these complications of first reducing and then expanding the file systems, this method will not be considered here.

An alternative approach is to create an archive of the files on each partition as a tar file and then compress it. Using this method, only the existing files will be backed up, and not any empty space, so it should be smaller than a corresponding image file. On restoration, the tar files can be decompressed to a preformatted partition of any size at least as large as the files themselves. No file system expansion would be necessary because the partition would have already been formatted to its full capacity.

### Backup Raspbian

First we will backup the Raspbian OS.

We will start on our PC and fire up Linux. We will be doing a lot of this procedure by the command line, so if you have booted into a desktop environment, launch your normal terminal program (Terminal, LXTerminal or similar). This should drop you into your home directory (/home/\<username\>  or just '~' for short)

1. Create a folder called `os/raspbian` in your home folder to store your backup in.

</br>$ mkdir -p ~/os/raspbian
2. Insert your uSD card that has your customised Raspbian OS on it into the USB reader and insert it into a free USB slot of the PC. You need to note what device Linux has assigned it (e.g. `/dev/sdb`) and where it has been mounted (e.g. `/media/<username>/boot` or `/root` etc).</br> Some Linux OSes may automoint the partitions on this SD card, so in this case you can type `mount` to identify the device and where it's partitions have been mounted and skip the next step. For this tutorial, we will assume the SD card is referenced as /dev/sdb with /dev/sdb1 mounted at `/media/<username>/boot` and /dev/sdb2 mounted at `/media/<username>/root`. If yours is mounted at a different location, please replace appropriately in the following steps.
3. If it has not been auto-mounted, you will need to manually mount the partitions on the device.</br>$ dmesg</br>Look for the recent logs at the end of the dmesg output to identify the name of the most recently added device. You then need to create a mountpoint for each partition on the device. We will assume the device has been assigned `/dev/sdb` and has 2 partitions (`/dev/sdb1` and `/dev/sdb2`) named boot and root</br>$ sudo mkdir /media/\<username\>/boot</br>$ sudo mkdir /media/\<username\>/root</br>$ sudo mount /dev/sdb1 /media/\<username\>/boot</br>$ sudo mount /dev/sdb2 /media/\<username\>/root
4. Now we will take a copy of our SD card and store it in 2 archive files.</br>
$ cd /media/\<username\>/boot</br>
$ tar cvpf ~/os/raspbian/boot.tar .</br>
$ cd /media/\<username\>/root</br>
$ tar cvpf ~/os/raspbian/root.tar . --exclude=./proc/* --exclude=./sys/* --exclude=./dev/pts/*</br>
$ cd ~/os/raspbian</br>
$ xz -9 -e boot.tar</br>
$ xz -9 -e root.tar</br>
You should now have 2 files in `~/os/raspbian` called `boot.tar.xz` and `root.tar.xz`
* Finally we will remove the Raspbian OS</br>
$ umount /media/\<username\>boot</br>
$ umount /media/\<username\>root</br>
and then you may eject and remove the Raspbian OS SD card.

### Backup Retropie

Now we will backup the other OS of Retropie, which is just a repeat of the operation to backup our Raspbian OS.

1. Create a folder called `os/retropie` in your home folder to store your backup in.</br>$ mkdir -p ~/os/retropie
2. Insert your uSD card that has your customised Retropie OS on it into the USB reader and insert it into a free USB slot of the PC. You need to note what device Linux has assigned it (e.g. `/dev/sdb`) and where it has been mounted (e.g. `/media/<username>/boot` or `/root` etc).</br> Some Linux OSes may automoint the partitions on this SD card, so in this case you can type `mount` to identify the device and where it's partitions have been mounted and skip the next step. For this tutorial, we will assume the SD card is referenced as /dev/sdb with /dev/sdb1 mounted at `/media/<username>/boot` and /dev/sdb2 mounted at `/media/<username>/root`. If yours is mounted at a different location, please replace appropriately in the following steps.
3. If it has not been auto-mounted, you will need to manually mount the partitions on the device.</br>$ dmesg</br>Look for the recent logs at the end of the dmesg output to identify the name of the most recently added device. You then need to create a mountpoint for each partition on the device. We will assume the device has been assigned `/dev/sdb` and has 2 partitions (`/dev/sdb1` and `/dev/sdb2`) named boot and root</br>( we will assume the `/media/<username>/boot` and`/media/<username>/root` folders still exist from backing up Raspbian)</br>$ sudo mount /dev/sdb1 /media/\<username\>/boot</br>$ sudo mount /dev/sdb2 /media/\<username\>/root
4. Now we will take a copy of our SD card and store it in 2 archive files.</br>
$ cd /media/\<username\>/boot</br>
$ tar cvpf ~/os/retropie/boot.tar .</br>
$ cd /media/\<username\>/root</br>
$ tar cvpf ~/os/retropie/root.tar . --exclude=./proc/* --exclude=./sys/* --exclude=./dev/pts/*</br>
$ cd ~/os/retropie</br>
$ xz -9 -e boot.tar</br>
$ xz -9 -e root.tar</br>
You should now have 2 files in `~/os/retropie` called `boot.tar.xz` and `root.tar.xz`

## Step 2 - Add OS Meta Data

## Step 3 - Make a PINN Bootable SD card

## Step 4 - Install the custom backups