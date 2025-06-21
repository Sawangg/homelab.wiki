# Local install on Arch

```sh
doas pacman -S talosctl fluxcd nmap
yay -S kubecolor # Not needed but can be useful
```

> [!IMPORTANT]
> TODO: Use Omni, don't patch extra cilium manifests and patch Flux to install without a CNI

# Create a Git repository

For automated GitHub Actions pull requests to work, you will need to enable `Allow GitHub Actions to create and approve pull requests`, for your repository, which can be found at `https://github.com/<ORG>/<REPO>/settings/actions`.

# Download Talos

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

Here is a command using `nmap` to list all Talos running instances on your local network (change the local IP if needed)
```sh
nmap -Pn -n -p 50000 192.168.1.0/24 -vv | grep 'Discovered' | awk '{print $6}'
```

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

Next add your secrets in the external secret provider of choice (default Gitlab), change the ref in `ClusterSecretStore` and add all of the needed secrets. 

## Edit the IP pool

Configure `Cilium`'s ip pool to match your local network in the `ippool.yaml` file

## Edit the Gateways

Edit the `external-https-gateway.yaml` & `internal-https-gateway.yaml` files and change the hostname with your own. Also edit the IPs in the annotation so they are in the range of the previously edited IP pool. 

## Edit the External-DNS value

Change the ip address with your public ip address

## Start the apps

Once everything is ready, simply start Flux's sync
```sh
kubectl apply -f clusters/staging/flux-system/gotk-sync.yaml
kubectl get ClusterSecretStores --all-namespaces # Make sure the external secret store is working
```

## Configure your router to access your services

Run this command to get the external IP of `external-https-gateway`:

```sh
kubectl get gateway external-https-gateway
```
Now, go inside your router, open the port `443` and redirect it to this address. If everything is up and running, you should be able to access the services from the internet.

> [!IMPORTANT]
> Make sure you forward the IP address of the **EXTERNAL** gateway and not the internal one.

## Access internal applications

Edit your local machine's DNS with the IP address of the Pi-hole service to access the internal services