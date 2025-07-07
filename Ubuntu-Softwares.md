# Base softwares


* To add new user 
```
sudo adduser username 
```
 * Install GDebi: 
```
sudo apt install gdebi 
```

## Install anydesk

***

Download anydesk from official site
To disable Wayland on Ubuntu, follow these steps:
```
sudo nano /etc/gdm3/custom.conf
```
```
WaylandEnable=false 
```
* Press Ctrl + X to exit. 

* Press Y to confirm the changes. 

* Press Enter to save the file. 
```
sudo systemctl restart gdm3
```
Install anydesk using Gdebi

***
## Forticlient VPN

***
Download vpn pacakage from :
```
wget https://links.fortinet.com/forticlient/deb/vpnagent 
```
Download dependecy packages:
> Download libappindicator1 
```
wget http://mirrors.kernel.org/ubuntu/pool/universe/liba/libappindicator/libappindicator1_12.10.1+20.10.20200706.1-0ubuntu1_amd64.deb  
```

> Download dependency required by libappindicator1 
```
wget http://mirrors.kernel.org/ubuntu/pool/universe/libd/libdbusmenu/libdbusmenu-gtk4_16.04.1+18.10.20180917-0ubuntu8_amd64.deb 
```
  

> Install both packages 
```
sudo apt install ./libappindicator1_12.10.1+20.10.20200706.1-0ubuntu1_amd64.deb ./libdbusmenu-gtk4_16.04.1+18.10.20180917-0ubuntu8_amd64.deb  
```
  

 Install Forticlient VPN 
```
sudo dpkg -i vpnagent 
```


***
## Edge Browser install

***
Download edge
```
wget https://packages.microsoft.com/repos/edge/pool/main/m/microsoft-edge-stable/microsoft-edge-stable_130.0.2849.56-1_amd64.deb -O microsoft-edge-stable.deb
```
Install edge
```
sudo dpkg -i microsoft-edge-stable.deb
```

***
## Steps to change swap from 4GB to 16 GB in ubuntu 


### Check current swap status: 
```
swapon --show 
free -h 
 ``` 

### Disable and remove existing swap: 
 ``` 
sudo swapoff -a 
sudo rm -f /swapfile 
   ``` 

### Create a new 8GB swap file: 
 ``` 
sudo fallocate -l 16G /swapfile || sudo dd if=/dev/zero of=/swapfile bs=1M count=16384
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
  ```  

### Verify the new swap: 
 ``` 
swapon --show 
free -h 
  ```  

### Make the swap file permanent: 
 ``` 
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab 
   ``` 

### Optimize swap performance: 
 ``` 
echo 'vm.swappiness=10' | sudo tee -a /etc/sysctl.conf 
sudo sysctl vm.swappiness=10 
   ``` 

### Final check: 
 ``` 
free -h 
swapon --show 
cat /etc/fstab 
 ``` 
### 8.Remove existing additional swap 
 ``` 
sudo rm -f /swap.img 
   ``` 

***

ESET 
```
wget --no-check-certificate --user=infra_transfer --password=Ecssupport09 https://192.168.76.142/remote.php/webdav/Admin%20Softwares/UBUNTU/PROTECTAgentInstaller.sh
```
```
sudo sh ./PROTECTAgentInstaller.sh   
```
To check the installation is correct(try after restart)
```
telnet esetep.ecsfin.com 222
```

***
# Developer softwares

***

* Install OpenJDK 8
```
sudo apt install openjdk-8-jdk
```
* Install OpenJDK 17
```
sudo apt install openjdk-17-jdk
```
* Install OpenJDK Latest
```
sudo apt install openjdk-21-jdk
```
* Maven
```
sudo apt install maven
```
* Git
```
sudo apt install git
```
* File Zila
```
sudo apt install filezilla
```








