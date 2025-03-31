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

Here is a command using `nmap` to list all Talos running instances on your local network
```sh
nmap -Pn -n -p 50000 192.168.1.0/24 -vv | grep 'Discovered'
```

## Patch Cilium

Generate the cilium conf:
```sh
helm repo add cilium https://helm.cilium.io/
helm repo update
helm template \
    cilium \
    cilium/cilium \
    --version 1.15.6 \
    --namespace kube-system \
    --set ipam.mode=kubernetes \
    --set kubeProxyReplacement=true \
    --set l2announcements.enabled=true \
    --set externalIPs.enabled=true \
    --set gatewayAPI.enabled=true \
    --set gatewayAPI.enableAlpn=true \
    --set gatewayAPI.enableAppProtocol=true \
    --set securityContext.capabilities.ciliumAgent="{CHOWN,KILL,NET_ADMIN,NET_RAW,IPC_LOCK,SYS_ADMIN,SYS_RESOURCE,DAC_OVERRIDE,FOWNER,SETGID,SETUID}" \
    --set securityContext.capabilities.cleanCiliumState="{NET_ADMIN,SYS_ADMIN,SYS_RESOURCE}" \
    --set cgroup.autoMount.enabled=false \
    --set cgroup.hostRoot=/sys/fs/cgroup \
    --set k8sServiceHost=localhost \
    --set k8sServicePort=7445 > cilium.yml
```
Change the content of `patch.yml` with the content of the newly created `cilium.yml`

## Patch FluxCD

Download [https://github.com/fluxcd/flux2/releases/latest/download/install.yaml](https://github.com/fluxcd/flux2/releases/latest/download/install.yaml) and add the content of the `install.yaml` file to the `patch.yml`

## Install the machines

Next generate the configs
```sh
mkdir talos-configs
cd talos-configs
talosctl gen config homelab https://<cluster-endpoint>:6443 --config-patch @patches/gateway-api.yml --config-patch @patches/cilium.yml --config-patch @patches/fluxcd.yml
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
talosctl bootstrap --nodes <node IP> --talosconfig=./talosconfig -e <endpoint IP/DNS name>
```

```sh
talosctl dashboard -n <node IP> --talosconfig=./talosconfig -e <endpoint IP/DNS name>
```
You can then monitor if everything is working correctly and if so perfect! You just have to retrieve the kubeconfig

```sh
talosctl kubeconfig --nodes <node IP> --talosconfig=./talosconfig
```
You can now access your cluster using `kubectl` on your local machine!

```sh
kubectl get nodes
kubectl get pods --all-namespaces
```