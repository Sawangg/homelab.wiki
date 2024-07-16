## Install
Download the ARM image you want to use and run this command to flash it onto the SD card or the storage you want to use
```sh
dd if=<image>.img of=/dev/sda bs=4M status=progress
```
Once it's done, start your machine.

## Login
The default username and password is `root:voidlinux`. First thing is to configure the timezone
```sh
ln -sf /usr/share/zoneinfo/<timezone> /etc/localtime
```

## Connect to wifi
https://wiki.archlinux.org/title/Wpa_supplicant
```sh
wpa_supplicant -B -i <interface> -c /etc/wpa_supplicant/wpa_supplicant.conf
```
Prevent the DNS from being edited
```sh
chattr -i /etc/resolv.conf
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

## Update the system

```sh
sudo xbps-install -Su
```

## Install iwd

```sh
sudo xbps-install iwd
sudo ln -s /etc/sv/dbus /var/service/
sudo ln -s /etc/sv/iwd /var/service/
sudo sv start dbus
sudo sv start iwd
```

## Install docker
```sh
sudo xbps-install docker
sudo ln -s /etc/sv/docker /var/service/
sudo sv start docker
```

## Install Kubernetes
```sh
sudo xbps-install curl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/arm64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
kubectl version --client
```

