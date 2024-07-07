We're going to assume you're using `doas` to elevate privilege. You can replace it by the more common `sudo` or run everything in a root terminal (not recommended)

# Partition the SD card

Assuming my device is at `/dev/sda`. Use fdisk.

```sh
doas fdisk /dev/sda
```
- Type `o`. This will purge any partitions on the drive.  
- Type `p` to list partitions. To check if any partition is still present.  
- To create the boot partition: Type `n`, then `p` for primary, press `ENTER` for the first partition on the drive, press `ENTER` to accept the default first sector, then type `+512M` for the last sector.  
- Type `t`, then `c` to set the first partition to type W95 FAT32 (LBA).  
- To create the root partition: Type `n`, then `p` for primary, `ENTER` for the second partition on the drive, and then press `ENTER` twice to accept the default first and last sector.  
- Write the partition table and exit by typing `w`.  

# Format the two partitions
```sh
doas mkfs.vfat /dev/sda1
doas mkfs.ext4 /dev/sda2
```
If `mkfs.vfat` is an unknown command on your host machine, install `pacman -S dosfstools`.

# Mount the first partition
```sh
doas mount /dev/sda2 /mnt
doas mkdir /mnt/boot
doas mount /dev/sda1 /mnt/boot
```

# Download the image and extract

Download the image on [https://armtixlinux.org/images/](https://armtixlinux.org/images/) and extract it
```sh
curl -o armtix-dinit-20240303.tar.xz https://armtixlinux.org/images/armtix-dinit-20240303.tar.xz
doas tar -xJvf armtix-dinit-20240303.tar.xz -C /mnt
```
_*Update the image name with your own_

# Populate the boot folder for a Raspberry Pi 4

We need an extra step according to [https://info.armtixlinux.org/raspberrypi4.html](https://info.armtixlinux.org/raspberrypi4.html). Download the boot loader from the ALARM (ArchLinuxARM) repository
```sh
curl -o raspberrypi-bootloader-20240701-1-any.pkg.tar.xz https://ca.us.mirror.archlinuxarm.org/armv7h/alarm/raspberrypi-bootloader-20240701-1-any.pkg.tar.xz
doas tar -xJf raspberrypi-bootloader-20240701-1-any.pkg.tar.xz -C /mnt/boot
doas mv /mnt/boot/boot/* /mnt/boot
doas rm -r /mnt/boot/boot
```

Then create the file called `config.txt` in `/mnt/boot` using `doas vim /mnt/boot/config.txt` with the content
```
enable_uart=1
arm_64bit=1
kernel=/Image
initramfs /initramfs-linux.img followkernel
device-tree=/dtbs/broadcom/bcm2711-rpi-4-b.dtb
```

Then, print your partitions UUID with
```sh
doas blkid
```
Keep them in mind and create a new file called `cmdline.txt` in `/mnt/boot` using `doas vim /mnt/boot/cmdline.txt` with
```
root=PARTUUID=uuid-02 rw rootwait console=ttyAMA0,115200 kgdboc=ttyAMA0,115200 console=tty1 smsc95xx.turbo_mode=N dwc_otg.lpm_enable=0 loglevel=4 elevator=noop
```
Replace `uuid-02` with your own PARTUUID of `/dev/sda2` you have found in the result of `doas blkid`. 

# Update fstab

Open the fstab with
```sh
vim /mnt/etc/fstab
```

Now complete it with your own UUIDs
```
tmpfs		/tmp	tmpfs	defaults,nosuid,nodev   0       0
UUID=24f1b77b-c9f4-473d-9a74-dd2075701fc9 / ext4 defaults 0 1
UUID=DF19-4A9C /boot vfat defaults 0 2
```

# Fix sudo permissions
```sh
doas chown root:root /mnt/usr/bin/sudo
doas chmod 4755 /mnt/usr/bin/sudo
```

# Unmount
Don't forget to unmount before plugging your SD card.
```sh
doas umount /dev/sda1
doas umount /dev/sda2
```

Plug your device, you should see the login tty.

# Login
```
username: armlinux
password: armlinux 
```