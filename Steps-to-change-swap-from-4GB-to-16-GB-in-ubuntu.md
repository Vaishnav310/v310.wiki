# Steps to change swap from 4GB to 16 GB in ubuntu 

## Backup the data for user  

## Open terminal as root 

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
sudo fallocate -l 8G /swapfile || sudo dd if=/dev/zero of=/swapfile bs=1M count=8192 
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