## Install necessary tools: Ensure you have the necessary tools installed. You can install them using:

```
sudo apt-get update
```
```
sudo apt-get install lvm2
```

## Resize the physical volume: First, resize the physical volume to use the entire disk space.

```

sudo pvresize /dev/sda3
```
## Extend the logical volume: Next, extend the logical volume to use the additional space.
```
sudo lvextend -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
```
Resize the filesystem: Finally, resize the filesystem to use the new space.
```
sudo resize2fs /dev/ubuntu-vg/ubuntu-lv
```
### Reboot: Once the resizing is complete, reboot your system.