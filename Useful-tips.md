# Windows XP

## WebDAV shared folders
Windows XP only allows mapping webdav network drives on port 80. That's a problem, because SPICE webdav service  runs on port 9843.

To successfully map a shared folder from within Windows XP, follow these steps:
1) Download SPICE webdav daemon v2.2 (newer versions don't work on XP) from [here](https://www.spice-space.org/download/windows/spice-webdavd/). Pay attention to download the correct version for your architecture (x86 vs x64)
2) Install the package, reboot the VM
3) Open Services (run `services.msc`) and Stop & Disable the "Spice webdav proxy" service
4) Create a file called `service.bat` containing the following line and copy it to `C:\Program Files\SPICE webdavd\` folder:

`"C:\Program Files\SPICE webdavd\bin\spice-webdavd.exe" -p 80 --no-service`

5) Create a file called `invisible.vbs` containing the following line and copy it to `C:\Program Files\SPICE webdavd\` folder:

`CreateObject("Wscript.Shell").Run """" & WScript.Arguments(0) & """", 0, False`

6) Create a new shortcut (by right clicking on empty area in any folder and going New -> Shortcut. Paste the following as the location:

`wscript.exe "C:\Program Files\SPICE webdavd\invisible.vbs" "C:\Program Files\SPICE webdavd\service.bat"`

7) Move the newly created shortcut to your startup folder (by navigating to `shell:startup` in Windows Explorer)
8) Shut the VM down
9) Open VM's Configuration in UTM and go to Sharing -> Enable Directory Sharing. Click Path and create a folder, e.g. `WebDAV`
10) Open the Files app, and go to On My iPad -> UTM -> WebDAV -> Create a new folder, e.g. `Shared`. Optionally, copy a picture to the new folder.
11) Start the VM again, and open the following URL in a web browser [http://localhost:80/**Shared**](http://localhost:80/Shared). You should see a directory listing containing the test file you copied to the folder in the previous step. Notice that we use the name of the subfolder and not the name of the folder you selected in VM's Configuration.
12) At this point you should be able to use the same URL to map the network drive in My Computer.

## Modern web browser
[K-Meleon](http://kmeleonbrowser.org) is an up-to-date web browser that runs well on Windows XP. It used to be based on the same "Gecko" browser engine like [Firefox](https://mozilla.org/firefox) but has moved on to the alternative "Goanna" engine. This means it's less stable than more mainstream browsers. However it is a great option on Windows XP guests as it supports the latest SSL standards. The latest version at the time of writing is [76.4.3 from February 12, 2021](http://kmeleonbrowser.org/forum/read.php?19,154431). Whenever a new version becomes available, this is usually announced on the [home page of the project](http://kmeleonbrowser.org).

Firefox ESR 52.9.0 is the last version of Mozilla Firefox that supports Windows XP. You can download it [here](https://ftp.mozilla.org/pub/firefox/releases/52.9.0esr/win32/en-US/). If the installation fails, you need to patch your system first. Open Start, go to Windows Update and install all High Priority updates, then try to install Firefox again. To make the browsing even faster and safer, you can install uBlock Origin that blocks malicious and resource-heavy JavaScript ads. Firefox' official extension catalog contains an outdated version, but the latest version from [GitHub](https://github.com/gorhill/uBlock/releases/latest) is still compatible with Firefox 52.9.

## Clipboard sync on 64-bit Windows XP
When you download and run the latest Spice guest tools from [here](https://www.spice-space.org/download/windows/spice-guest-tools/), you'll get the following error message if you're using 64-bit version of Windows XP: "Windows XP 64 bit is an unsupported Windows version". Fortunately it is still possible to get the syncing to work:

1) Extract the downloaded installation exe file inside your Downloads folder using 7-Zip
2) Open Device Manager and you'll see a PCI device without a driver. Right click it, and choose to manually update driver. The following folder contains Windows XP x64 compatible driver:
`C:\Documents and Settings\Administrator\My Documents\Downloads\spice-guest-tools-latest\drivers\vioserial\2k3\amd64\`
3) Copy `vdagent.exe` from `C:\Documents and Settings\Administrator\My Documents\Downloads\spice-guest-tools-latest\32\` into your startup folder (by navigating to `shell:startup` in Windows Explorer).
4) Restart the VM. It should now have a working clipboard sync between iOS and the VM.

# Linux

## Mounting webdav shares
This guides targets Ubuntu/Debian, so please adjust accordingly wherever appropriate. Adapted from [this guide](https://sleeplessbeastie.eu/2017/09/04/how-to-mount-webdav-share/)

For both of these, you will need to install `dav2fs` (`sudo apt install dav2fs` or `sudo apt install davfs2` for arm64).

### Ad-hoc, manually
1. Make mount folder (`sudo mkdir -p /mnt/dav` or any other dir you want)
1. Mount folder (`sudo mount -t davfs -o noexec http://localhost:9843 /mnt/dav`)
   - When asked for credentials, do not enter any and just press `ENTER`
You can safely unmount by executing `sudo umount /mnt/dav`

### Permanently via `fstab`
1. Add fstab entry to your mount.
   - Replace `sausage` with the local user of your choice, or remove the `uid` and `gid` options entirely to mount as `root`.
   - Add `noauto` to the options if you'd like this to **not** be mounted on boot
   ```bash
   cat << EOF | sudo tee -a /etc/fstab
   
   # UMT webdav server
   http://localhost:9843 /mnt/dav davfs _netdev,user,uid=sausage,gid=sausage 0 0
   EOF
   ```
1. Add fake credentials line into the dav2fs secrets to prevent the auth prompt from blocking the mount
   ```bash
   cat << EOF | sudo tee -a /etc/davfs2/secrets
   
   # fake credentials for UMT webdav server
   /mnt/dav hello world
   EOF
   ```

1. Run `sudo mount /mnt/dav`


# ArchLinux aarch64
Running aarch64 (ARM64) machines in QEMU requires supplying kernel and RAM disk images in addition to a disk image. If you download the official UTM ArchLinux image from [here](https://github.com/utmapp/vm-downloads/releases/tag/archlinux-arm64) and you run a system update, you won't be able to boot the VM again unless you follow these steps:

1) Run `nano /etc/pacman.conf` and edit one line in the file so it says `SigLevel = Never`. (This step is not necessary if you did all the work to make signature verification work. If you didn't, this is the convenient way.)
2) Run `pacman -Suy`. Pacman has a peculiarity of having just 10 second timeout, so it is possible that some of the packages will fail to download on the first try. Simply keep running this command until all packages successfully download and install.
3) You'll notice, that during the update the following two files are created: `/boot/Image` and `/boot/initramfs-linux.img`. These are the new kernel and RAM disks we need to use for subsequent boots.
4) You can choose any other method of extracting these files from the VM, but the easiest way is to use scp to copy these files to a second machine (e.g. your Mac).

`scp /boot/Image user@192.168.1.70:~`

`scp /boot/initramfs-linux.img user@192.168.1.70:~`

5) Shut down the VM by running `poweroff`
6) Copy the `Image` and `initramfs-linux.img` to the UTM folder on your iPhone/iPad
7) Open the Configuration of the aarch64 VM, go to Drives/Images and select select `Image` as the Linux Kernel, and `initramfs-linux.img` as Linux RAM Disk.
8) Boot the VM, it is now up to date. You'll have to repeat these steps every time a Linux firmware package gets updated by pacman.