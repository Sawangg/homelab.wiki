# Install local dependencies

## Ansible
First, we'll install Ansible locally on our main PC or any UNIX machine you want. In this example, I'm running it in my local Artix Linux
```sh
doas pacman -S ansible-core sshpass
ansible --version
```
Next, we're going to install `netaddr` on our machine. You can install via pip or your package manager
```sh
doas pacman -S python-netaddr
```
Finally, we'll need to install the required collections by running
```sh
ansible-galaxy collection install -r ./Ansible/requirements.yml
```

## Kubectl
We're also going to install `kubectl` locally to interact with our cluster.
```sh
scp user@your-ip:~/.kube/config ~/.kube/config
```


# Run our cluster
First, edit the `hosts.ini` file to match with your ips. Then you'll have to edit `inventory/global_vars/all.yml` to match your environment (ex: username of your user account on the server).

## ☸️ Create Cluster

Start provisioning of the cluster using the following command:
```sh
ansible-playbook site.yml -i inventory/my-cluster/hosts.ini -k -K
```

## 🔥 Remove k3s cluster
```sh
ansible-playbook reset.yml -i inventory/hosts.ini -k -K
```

## Access our cluster
To access our cluster on our local machine, we can run the following
```sh
mkdir -p ~/.kube
scp user@your-ip:~/.kube/config ~/.kube/config
kubectl get nodes
```

