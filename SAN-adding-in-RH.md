# SAN adding in RH
install iscsi

```
yum install iscsi* -y
```
Start service
```
systemctl start iscsid
```
Enable the service
```
systemctl enable iscsid
```
To find IQN
```
cat /etc/iscsi/initiatorname.iscsi
```
```
iscsiadm -m discovery -t sendtargets -p 192.168.75.251 :3260
```
```
iscsiadm -m node -T iqn.1991-05.com.microsoft:ecstvm-storage2-ppptechdb-192.168.75.150-target --login 
```
