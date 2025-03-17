 # New Red Hat VM creation
***

1. System update

```
yum update -y
```
2. Stop firewall
```
systemctl stop firewalld
```
3.Disable firewall
```
systemctl disable firewalld
 ```
3.getenforce
```
getenforce
```
4.SELINUX disabled
```
sed -i 's/SELINUX=enforcing/SELINUX=disabled/' /etc/selinux/config  
```
5.restart
```
init 6 
```
***
Adding HDD
 
> add hdd eg :100 GB
1. list all drives
```
lsblk
 ```

idf latest added hdd is not sdb then init 6
```
fdisk /dev/sdb
```
* n
* p
 
* enter
* enter
* enter
 
* w
``` 
mkfs.xfs /dev/sdb1
```
``` 
cd /
```
```
mkdir /u01
```
```
ls -lrt
```
```
chown -R imsadmin:imsadmin /u01/  
```
```
ls -lrt
```
``` 
blkid 
```  

 > (copy the UUID of sdb1 and paste into the below UUID script)
 
 ```
vi /etc/fstab
 ```
> i  (insert)
1. paste the below UUID scrip
``` 
UUID=05595832-9c9c-47bd-8552-7b97da9b51c2		/u01  xfs   defaults 0 0
```
or
/dev/sdb1		/u01  xfs   defaults 0 0
 
 
* esc (to exit editor)
* :wq (save and exit vi)
 ```
lsblk
```
```
mount -a
```
```
lsblk
```
 
Done!!!
