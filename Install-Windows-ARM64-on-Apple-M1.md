![Screenshot](images/windows_screen_0.png)

## Downloads

* [UTM](https://github.com/utmapp/UTM/releases) (v2.0.13 or higher)
* [Windows for ARM](https://www.microsoft.com/en-us/software-download/windowsinsiderpreviewARM64) (build 20231 or higher)
* [VirtIO Drivers](https://github.com/utmapp/qemu/releases/download/v5.2.0-rc3-asi/virtio-win-arm64-0.1.190-signed.iso) (v0.1.190 or higher)

## Instructions

1. Open UTM and create a new virtual machine.

![Step 1](images/windows_screen_1.png)

2. Give the VM a name and optionally choose an icon.

![Step 2](images/windows_screen_2.png)

3. In System, select the "ARM64 (aarch64)" architecture, and specify the amount of memory. At least half of your computer's total memory is recommended for performance.

![Step 3](images/windows_screen_3.png)

4. In Drives, select "Import Drive" and select the Windows 10 VHDX that you've downloaded.

![Step 4](images/windows_screen_4.png)

5. After importing the drive, you must set the interface to NVMe.

![Step 5](images/windows_screen_5.png)

6. Now click "New Drive" and check Removable and click Create to make add CD drive.

![Step 6](images/windows_screen_6.png)

7. Save the VM, and select it in the sidebar. On the bottom right, click Browse and select the VirtIO drivers ISO.

![Step 7](images/windows_screen_7.png)

8. Follow the Windows installer. If you have issues with the mouse, press the mouse capture button in the toolbar to send mouse input directly. Press Control+Option together to exit mouse capture mode. Sometimes, due to driver issues, you can enter and exit capture mode and the mouse cursor works normally again.

![Step 8](images/windows_screen_8.png)

9. Once installation is complete and you've logged in, we can proceed to install the network driver. With the VirtIO driver ISO mounted in the D: drive, open Windows Explorer and browse to `D:\`. Right click `netkvm.inf` and select Install.

![Step 9](images/windows_screen_9.png)

Note that due to libslirp limitations, `ping` will not work and so Windows may think that there is still no internet connection.

## Troubleshooting

### VM runs too slow or will not boot

On older builds of UTM, the hypervisor is not enabled automatically. From the menu bar, go to UTM -> Preferences (Cmd+,) and if you have these options, make sure "use hypervisor" is checked. If it is already checked **uncheck and check it again**.

![Preferences](images/preferences_screen.png)
