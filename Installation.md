# Install Void Linux
Download the [Void ARM image](https://voidlinux.org/download/#arm) you want to use and run this command to flash it onto the SD card or any other storage
```sh
dd if=<image>.img of=/dev/sdX bs=4M status=progress
```
Once it's done, resize the root partition using `fdisk`. You can then start your server

## Login
The default username and password for Void Linux is `root:voidlinux`. First thing is to configure the timezone
```sh
ln -sf /usr/share/zoneinfo/<timezone> /etc/localtime
```

## Resize the filesystem
We resized the partition but we need to expand our filesystem to use the available space.
```sh
sudo resize2fs /dev/sdX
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
visudo # Uncomment wheel group
```

Restart the SSH service and connect
```sh
sv restart sshd
```

## Optional: Install iwd

```sh
sudo xbps-install iwd
sudo ln -s /etc/sv/dbus /var/service/
sudo ln -s /etc/sv/iwd /var/service/
sudo sv start dbus
sudo sv start iwd
```

# Install Ansible dependencies
To run our our Ansible playbooks, we need to install the managed node requirements
```sh
sudo xbps-install python3 python3-pip
```