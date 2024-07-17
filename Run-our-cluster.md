# Install Ansible

First, we'll install Ansible on our main PC or any UNIX machine you want. In this example, I'm running it in Artix Linux
```sh
doas pacman -S ansible-core sshpass
ansible --version
```