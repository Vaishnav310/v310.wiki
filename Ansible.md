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