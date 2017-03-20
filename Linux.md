# Como formatar um pendrive

Source: https://tecadmin.net/format-usb-in-linux/

## 1. Insert USB and Identify Volume

Insert USB drive into your system and identify your USB drive correctly. This is only step where you need to take care, because your may format wrong disk if not correctly identify your disk.

```
root@tecadmin:~$ df -h

Filesystem      Size  Used Avail Use% Mounted on
/dev/sda1       28G    24G  2.3G  92% /
udev            1.4G   12K  1.4G   1% /dev
tmpfs           277M  1.2M  276M   1% /run
none            5.0M     0  5.0M   0% /run/lock
none            1.4G   34M  1.4G   3% /run/shm
/dev/sdc1      14.8G  1.4G  13.4G  10% /media/tecadmin
```

## 2. Format USB Drive

When we attach any USB drive in Ubuntu system, it automatically mounted and we can not format ant disk on Linux systems which is already mounted. So first un-mount this USB drive using following command.

`$ sudo umount /dev/sdc1`

Now use one of following command as per file system you want. To format a USB drive mostly users prefer vfat and ntfs file systems because they can be easily use on Windows operating system.

**Format with vFat FileSystem:**

`$ sudo mkfs.vfat /dev/sdc1`

**Format with NTFS FileSystem:**

`$ sudo mkfs.ntfs /dev/sdc1`

**Format with EXT4 FileSystem:**

`$ sudo mkfs.ext4 /dev/sdc1`

Similarly you can format USB Flash drive with any required file system.

---

# Copiar uma imagem ISO para o pendrive (bootable)

```
dd  if=<source file name> of=<target file name> [Options]
```

Listar dispositivos:


```
willianribeiro:perceptool-front$ df -h
Filesystem      Size  Used Avail Use% Mounted on
udev            2,9G     0  2,9G   0% /dev
tmpfs           581M  8,7M  573M   2% /run
/dev/sda5        47G   11G   35G  24% /
tmpfs           2,9G  645M  2,3G  23% /dev/shm
tmpfs           5,0M  4,0K  5,0M   1% /run/lock
tmpfs           2,9G     0  2,9G   0% /sys/fs/cgroup
/dev/sda7       126G  9,9G  110G   9% /home
/dev/sda3       269G   95G  175G  36% /windows
tmpfs           581M   60K  581M   1% /run/user/1000
/dev/sdb1       7,5G   49M  7,5G   1% /media/willianribeiro/1515E01F6B90FA7C
```

Fazer a cópia:

```
dd if=ubuntu.iso of=/dev/sdb1 bs=512
```