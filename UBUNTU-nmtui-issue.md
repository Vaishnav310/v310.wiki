1. Install NetworkManager (if not already):
```
sudo apt install network-manager
```
2. Change the Netplan config to use NetworkManager:
```
/etc/netplan/filename present in this folder
```

```
network:
  version: 2
  renderer: NetworkManager
  ethernets:
    ens18:
      dhcp4: no
      addresses:
        - 192.168.65.60/24
      gateway4: 192.168.65.1
      nameservers:
        addresses:
          - 192.168.65.1
          - 192.168.75.101
```
🔁 Note change ens according to ens before

3. Apply the config:
```
sudo netplan apply
```
4. Start and enable NetworkManager:
```
sudo systemctl enable NetworkManager
sudo systemctl start NetworkManager
```
Now you should see ens18 in nmtui.
# /etc/netplan/01-netcfg.yaml
For DHCP in UBUNTU servers
```
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: true
```


## Ensure NetworkManager is allowed to manage interfaces
Edit NetworkManager config and set “managed=true”, then restart NetworkManager:

```
sudo nano /etc/NetworkManager/NetworkManager.conf
```
Add (or ensure) this exists:

```
[ifupdown]
managed=true

```
Then:

```
sudo systemctl restart NetworkManager

```