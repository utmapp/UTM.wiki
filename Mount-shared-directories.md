
Install `open-vm-tools` and mount shared directory with
`mount -t 9p -o trans=virtio share [mount point] -oversion=9p2000.L` *


To mount automatically at boot, insert the following in your fstab: **
```
# Shared folder - /mnt/shared
share /mnt/share 9p noauto,x-systemd.automount,x-systemd.device-timeout=10,timeo=14,x-systemd.idle-timeout=0,trans=virtio,version=9p2000.L,rw 0 0
```

\* Source: [Arch linux wiki](https://wiki.archlinux.org/title/NFS#Mount_using_.2Fetc.2Ffstab_with_systemd)\
** Source: [Qemu.org](https://wiki.qemu.org/Documentation/9psetup#Mounting_the_shared_path)