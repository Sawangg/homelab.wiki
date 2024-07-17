_Replace `/dev/sdX` with your actual disk in the following instructions as well as `doas` with `sudo` if you're base system is using `sudo`._

Download the [Void ARM image](https://voidlinux.org/download/#arm) you want to use and run this command to flash it onto the SD card or any other storage
```sh
doas dd if=<image>.img of=/dev/sdX bs=4M status=progress
```
Once it's done, you should resize the root partition using `fdisk` to use the available space.
```sh
doas fdisk /dev/sdX # Press E then select the root partition then ENTER then W
doas resize2fs /dev/sdX # Make sure to select the root partition
```
You can then start your server and plug a keyboard and screen to it.

## Login
The default username and password for the root account of Void Linux is `root:voidlinux`. First, we'll configure the timezone
```sh
ln -sf /usr/share/zoneinfo/<timezone> /etc/localtime
```

## Optional: Connect to wifi
https://wiki.archlinux.org/title/Wpa_supplicant
```sh
wpa_supplicant -B -i <interface> -c /etc/wpa_supplicant/wpa_supplicant.conf
```
Prevent the DNS from being edited
```sh
chattr -i /etc/resolv.conf
```

## Update the system
```sh
xbps-install -Su
```

## Create a new user account
```sh
useradd -m -G wheel -s /bin/bash <new_username>
passwd <new_username>
```

## Replace `sudo` with `doas`
```sh
xbps-install opendoas
echo "permit keepenv :wheel" > /etc/doas.conf
echo "ignorepkg=sudo" > /etc/xbps.d/10-ignore.conf
xbps-remove sudo
```

Restart the SSH service and connect
```sh
sv restart sshd
```

## Install Ansible dependencies
To run our our Ansible playbooks, we need to install the managed node requirements
```sh
sudo xbps-install python3 python3-pip
```

Your server is now ready to be used!