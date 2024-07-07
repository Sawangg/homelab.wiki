# Partition the SD card

Assuming my device is at /dev/sda. Use fdisk.

```sh
fdisk /dev/sda
```
- Type o. This will purge any partitions on the drive.  
- Type p to list partitions. To check if any partition is still present.  
- To create the boot partition: Type n, then p for primary, 1 for the first partition on the drive, press ENTER to accept the default first sector, then type +512M for the last sector.  
- Type t, then c to set the first partition to type W95 FAT32 (LBA).  
- To create the root partition: Type n, then p for primary, 2 for the second partition on the drive, and then press ENTER twice to accept the default first and last sector.  
- Write the partition table and exit by typing w.  

# Format the two partitions
```sh
mkfs.vfat /dev/sda1
mkfs.ext4 /dev/sda2
```
If `mkfs.vfat` is an unknown command on your host machine, install `pacman -S dosfstools`.

# Mount the partitions
```sh
mkdir temp
cd temp
mkdir boot
mkdir root
mount /dev/sda1 ./boot
mount /dev/sda2 ./root
```

# Download the image and extract

Download the image on [https://armtixlinux.org/images/](https://armtixlinux.org/images/) and extract it
```sh
curl -o armtix-dinit-20240303.tar.xz https://armtixlinux.org/images/armtix-dinit-20240303.tar.xz
tar -xJvf armtix-dinit-20240303.tar.xz -C root
```
_*Update the image name with your own_

# Populate the boot folder

Copy the files in the boot directory to the boot partition.
```
mv ./root/boot/* ./boot
```

## Optional: Populate a boot folder for Raspberry Pi 4

The method above will not work for the Raspberry Pi 4 according to [https://info.armtixlinux.org/raspberrypi4.html](https://info.armtixlinux.org/raspberrypi4.html). Instead download the boot loader from the ALARM (ArchLinuxARM) repository
```sh
curl -o raspberrypi-bootloader-20240701-1-any.pkg.tar.xz https://ca.us.mirror.archlinuxarm.org/armv7h/alarm/raspberrypi-bootloader-20240701-1-any.pkg.tar.xz
tar -xJf raspberrypi-bootloader-20240701-1-any.pkg.tar.xz -C boot
cd ./boot/boot
mv * ..
cd ..
rm -r boot
cd ..
```

# Update fstab

Open the fstab with
```sh
vim ./root/etc/fstab
```

Now add this line
```
/dev/mmcblk1p1  /boot   vfat    defaults        0       0
```

# Fix sudo permissions
```sh
chmod 4755 ./root/usr/bin/sudo
```

# Unmount
Don't forget to unmount before plugging your SD card.
```sh
umount /dev/sda1
umount /dev/sda2
```

# Login

```
username: armlinux
password: armlinux 
```