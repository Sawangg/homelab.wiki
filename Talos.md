# Install `talosctl` on Arch based distros

```sh
doas pacman -S talosctl
```

# Download the image

Go to [https://factory.talos.dev/](https://factory.talos.dev/) and download the appropriate image for your server. In this example I'm using a raw metal arm based image

# Write the image to disk

```sh
xz -d metal-arm64.raw.xz
doas dd if=metal-arm64.raw of=/dev/your-disk conv=fsync bs=4M # be careful to choose the correct disk
rm metal-arm64.raw # if you don't want to keep the image locally
```

# Install Talos

Now you must get the IP address of your server on your local network (use your router DHCP or any other mean) and make sure your machine can ping it. If all is good, you can run the following

```sh
talosctl apply-config --insecure --mode=interactive --nodes <node IP or DNS name>
```
Install it using the interactive TUI. You can see the progress of the install on the machine by running

```sh
talosctl dmesg -f -n <node IP or DNS name>
```
If everything is working correctly, you should get the following message

```txt
[talos] machine is running and ready
```
If you got it, perfect! You just have to retrive the kubeconfig

```sh
talosctl kubeconfig -n <node IP or DNS name>
```
You can now access your cluster using `kubectl`!

```sh
kubectl get nodes
```
