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

