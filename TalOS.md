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

## Define the Kubernetes Endpoint

Endpoints are the IPs of all the controlplanes

## Create the cluster

Next generate the configs
```sh
mkdir talos-configs
cd talos-configs
talosctl gen config homelab <cluster-endpoint>
```
Edit `controlpane.yml` with the following value

```yml
cluster:
  network:
    cni:
      name: none
```

To create a controlplane:
```sh
talosctl apply-config --insecure --nodes <node IP> --file controlplane.yaml
```

Now configure the endpoints to the talosconfig file
```sh
talosctl config endpoint <endpoint IPs separated by spaces> --talosconfig=./talosconfig
```

Next bootstrap:
```sh
talosctl bootstrap --nodes <node IP> --talosconfig=./talosconfig
```

```sh
talosctl dashboard -n <node IP> --talosconfig=./talosconfig
```
You can then monitor if everything is working correctly and if so perfect! You just have to retrieve the kubeconfig

```sh
talosctl kubeconfig --nodes <node IP> --talosconfig=./talosconfig
```
You can now access your cluster using `kubectl` on your local machine!

```sh
kubectl get nodes
```