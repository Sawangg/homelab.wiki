# Local install on Arch

```sh
doas pacman -S talosctl fluxcd
yay -S kubecolor
```

> [!IMPORTANT]
> TODO: Use Omni, don't patch extra cilium manifests and patch Flux to install without a CNI

# Download the image

Go to [https://factory.talos.dev/](https://factory.talos.dev/) and download the appropriate image for your server. In this example I'm using a raw metal arm based image

# Write the image to server's disk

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

## Patches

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
    --set bgpControlPlane.enabled=true \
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
Change the content of `patches/cilium.yml` with the content of the newly created `cilium.yml`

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

Wait some times and next bootstrap:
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

## Deploy a cluster

### External secrets

Generate an access token [here](https://gitlab.com/-/user_settings/personal_access_tokens) with the `api` permission and paste it in the following secret.

> [!IMPORTANT]
> DO NOT ENCODE THE ACCESS TOKEN TO BASE64 (because of stringData)

```
apiVersion: v1
kind: Secret
metadata:
  name: gitlab-secret
  labels:
    type: gitlab
type: Opaque
stringData:
  token: **access token**
```

```sh
kubectl apply -f gitlab.yaml
```

Now edit the `cluster-secret-store` with the project id that you can find on the 3 dots at the top right of the repo. You can now add all of your secrets at the following url: `https://gitlab.com/<username>/<repo>/-/settings/ci_cd#js-cicd-variables-settings`

### Flux Git access token

Go to [https://github.com/settings/personal-access-tokens](https://github.com/settings/personal-access-tokens) and generate a personal access token. The permissions should be the following: 
- Administration -> Access: Read-only
- Contents -> Access: Read and write
- Metadata -> Access: Read-only

Now create a secret with your username and password and encode both values in base64. The value of the password should be your newly generated token.

> [!TIP]
> You can use `echo -n "my value to encode" | base64` to convert a text to base64

```
---
apiVersion: v1
kind: Secret
metadata:
  name: flux-system
  namespace: flux-system
type: Opaque
data:
  username: <BASE64>
  password: <BASE64>
```

You're now ready to deploy the flux controlled cluster. First add the Github token
```sh
kubectl apply -f secret.yaml
```

Next add your secrets in the external secret provider of choice (default Gitlab), change the ref in `ClusterSecretStore` and add all of the needed secrets. Finally, configure `Cilium`'s ip pool to match your local network. Once everything is ready, simply start Flux's sync
```sh
kubectl apply -f clusters/staging/flux-system/gotk-sync.yaml
kubectl get ClusterSecretStores --all-namespaces # Make sure the external secret store is working
```

## Configure your router to access your services

Now that the cluster is up and running, run this command to get the external ip of the traefik service:

```sh
kubectl get svc -A | grep LoadBalancer
```
Now, go inside your router, open the port 80 and 443 and redirect it to this address.