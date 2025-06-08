# Ansible installation

update the system
```
sudo apt update && sudo apt upgrade -y
```
install dependency
```
sudo apt install -y python3 python3-pip python3-venv git sshpass
```
Create a Python virtual environment
```
python3 -m venv ~/ansible-venv
```
```
source ~/ansible-venv/bin/activate
```
Install latest ansible with pip
```
pip install --upgrade pip
pip install ansible
```
To check Ansible version
```
ansible --version
```
To check if its working 
```
ansible localhost -m ping --connection=local
```
# Config of Ansible
To check if a key pair exists (private + public):
```
sudo ls /root/.ssh/
```
If it only lists:
authorized_keys

✅ To generate a new SSH key pair
```
ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa
```
It creates:

~/.ssh/filename (private key)

~/.ssh/filename.pub (public key)

Then you can copy the public key to a remote machine using:
```
ssh-copy-id -i ~/.ssh/id_rsa.pub ubuntu@<INSTANCE-PUBLIC-IP>
```

## Inventory setup
```
sudo nano inventory.ini
```
To check if its working
```
ansible -i inventory.ini -m ping all
```
## Playbook creation and execution
```
sudo nano Git_installation_playbook.yaml
```
paste it inside
```
---
- name: Install Git on remote servers
  hosts: all
  become: true  # Run as root using sudo
  tasks:

    - name: Ensure Git is installed (Ubuntu/Debian)
      apt:
        name: git
        state: present
      when: ansible_os_family == "Debian"

    - name: Ensure Git is installed (RHEL/CentOS)
      yum:
        name: git
        state: present
      when: ansible_os_family == "RedHat"
```
To apply to all host in inventory 
```
ansible-playbook -i inventory.ini Git_installation_playbook.yaml
```
For exectuting as non root user eg:imsadmin
```
ansible-playbook -i inventory.ini Git_installation_playbook.yaml --ask-become-pass

```
## Ansible galaxy role
```
ansible-galaxy role init myrole
```