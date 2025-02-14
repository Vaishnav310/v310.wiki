To delete a cluster in Proxmox, you need to follow these steps:

Stop the Cluster Services:
```
systemctl stop pve-cluster
systemctl stop corosync
```
Force Local Mode:
```
pmxcfs -l
```
Remove Configuration Files:
```
rm /etc/pve/corosync.conf
rm -r /etc/corosync/*
```
Kill Remaining Processes:
```
killall pmxcfs
```
Restart the Cluster Service:
```
systemctl start pve-cluster
```
These commands will remove the cluster configuration from the node. Make sure to back up any important data before proceeding