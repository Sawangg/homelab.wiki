# Install Ansible

First, we'll install Ansible on our main PC or any UNIX machine you want. In this example, I'm running it in Artix Linux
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

# Configure our cluster
Edit the `hosts.ini` file to match with your ips