![Screenshot](images/windows_screen_0.png)

## Downloads

* [UTM](https://github.com/utmapp/UTM/releases) (v2.0.13 or higher)
* [Windows for ARM](https://www.microsoft.com/en-us/software-download/windowsinsiderpreviewARM64) (build 20231 or higher)
* [VirtIO Drivers](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/latest-virtio/virtio-win.iso) (v0.1.190 or higher)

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

9. Once installation is complete and you've logged in, right click the Start button and open Command Prompt (Admin).

![Step 9](images/windows_screen_9.png)

10. Type in `bcdedit.exe -set TESTSIGNING ON` and press enter to enable unauthorized device drivers. Reboot the VM from the start menu.

![Step 10](images/windows_screen_10.png)

11. After rebooting, we can proceed to install the network driver. With the VirtIO driver ISO mounted in the D:\ drive, open Windows Explorer and browse to `D:\NetKVM\w10\ARM64`. Right click `netkvm.inf` and select Install.

![Step 11](images/windows_screen_11.png)

12. Select Install from the security pop-up. You should now be connected to the internet. Note that due to libslirp limitations, `ping` will not work and so Windows may think that there is still no internet connection.

![Step 12](images/windows_screen_12.png)
