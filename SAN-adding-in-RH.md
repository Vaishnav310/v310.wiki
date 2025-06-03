# SAN adding in RH
***

> install iscsi

```
yum install iscsi* -y
```
> Start service
```
systemctl start iscsid
```
> Enable the service
```
systemctl enable iscsid
```
> To find IQN
```
cat /etc/iscsi/initiatorname.iscsi
```
> Discover
```
iscsiadm -m discovery -t sendtargets -p 192.168.75.251 :3260
```
> Target

```
iscsiadm -m node -T iqn.1991-05.com.microsoft:ecstvm-storage2-ppptechdb-192.168.75.150-target --login 
```
### To refersh SAN after adding space
```
iscsiadm -m session --rescan
```
> It should show a successful