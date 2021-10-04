1. use your preferred partition manager to create a new partition,
it is advised to make this partition at least 32G
```
fdisk /dev/XXX 
```
2. create a file system (currently only ext{2,3,4} are supported)
```
mkfs.ext4 /dev/XXX
```
3. create mount point
```
mkdir /path/to/dir
```
4. mount partition
```
mount /dev/XXX /path/to/dir
```

Additionaly you may add newly created partition to `fstab`.