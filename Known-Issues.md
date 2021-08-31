Please check [the issues page](https://github.com/utmapp/UTM/issues) for all known issues and to report a new issue. Below is a list of current "major" issues and workarounds.

## Known Issues affecting all platforms (Mac and iOS)

### 3D graphics acceleration unavailable / Can't play games

*Issue*: Laggy desktop, video and games; error when launching games in VM.  
*Reason*: Work is ongoing to add 3D graphics capability to UTM. This will work with Linux guests. However Windows guest support for 3D graphics is not available at this time.

### [Can't browse the web](https://github.com/utmapp/UTM/issues/2353) / [VM appears to be offline](https://github.com/utmapp/UTM/issues/530)

*Issue*: "No Wifi" in VM / Error when browsing the web / Windows shows "No Internet Connection".  
*Reason*: A [problem within UTM's backend](https://github.com/utmapp/UTM/issues/2429) may prevent automatic internet settings from working for some users.  
*Workaround*: Change the DNS setting of the VM guest to manual and set a known-good server like [1.1.1.1](https://1.1.1.1).
*Note*: DNS change must be done in the guest OS, not in UTM's Network configuration.

### VM files are stored locally on device

*Issue*: UTM VM files are always stored on the device's internal storage.  
*Reason*: Due to the Apple Sandbox restrictions it's [not currently possible](https://github.com/utmapp/UTM/issues/132) to run VMs that are not stored in the UTM app folder. On Mac [this issue](https://github.com/utmapp/UTM/issues/1205) tracks this problem, as well.

### Can‘t SSH into VM even though Port Forwarding is enabled (2.1.2 and older)

*Issue*: After enabling port forwarding for SSH, the SSH connection from host to guest fails with an authentication or reset error.  
*Reason*: A bug in the emulated networking that affects UTM 2.1.2 and earlier, as well as 2.2.0 or later on macOS lower than 11.3.  
*Fix (macOS)*: Update to macOS 11.3 or later and UTM 2.2.0 or later.  
*Note*: It is not possible to forward a port if you are using bridged network mode. If using bridged networking, simply connect to the VM using the VM’s IP.  

## iOS-specific

### [Warning alert & black screen when starting a VM](https://github.com/utmapp/UTM/issues/2271)

*Issue*: Can't run VMs - black screen after pressing play button.  
*Reason*: UTM needs special "JIT" access to run VMs with good performance, which is normally unavailable on iOS. Please read the [iOS install instructions](https://getutm.app/install/).
If you want to use UTM without any workarounds, you need to get [UTM SE](https://github.com/utmapp/UTM#utm-se) (Slow Edition).

### [Crash on VM launch](https://github.com/utmapp/UTM/issues/95)

*Issue*: Crash or black screen when VM is started.  
*Reason*: Some resigning services and app improperly signs UTM. AppCake is an example of this. Use another app/service to resign. If you’re running a jailbroken device you do not need to resign the .ipa release and can install it directly. [More details here.](https://getutm.app/install/)

### [Can't run more than one VM at a time](https://github.com/utmapp/UTM/issues/9)

iOS has more limitations than macOS, so it's not currently feasible to run more than one VM simultaneously.

### UTM quits when the VM is shut down

*Issue*: When the VM is shut down, UTM animates away as if you closed it yourself.  
*Reason*: That's okay and related to [this underlying technical limitation](https://github.com/utmapp/UTM/issues/9).  
*Note*: If it just disappears without animation, that's [a crash](https://github.com/utmapp/UTM/issues/new?assignees=&labels=&template=bug_report.md&title=).

### [Can't import or select files](https://github.com/utmapp/UTM/issues/519)

*Issue*: Files are grayed out and can't be selected in the import file popup.  
*Reason*: UTM is installed incorrectly.  
*Workaround*: Reinstall UTM according to [the instructions](https://getutm.app/install/).

## macOS-specific

### [Windows ARM guest OS crashes with BSOD after first boot](https://github.com/utmapp/UTM/issues/2526)

*Issue*: After a Windows guest VM imported from VHDX file is shut down, it will not boot anymore and crash with BSOD.  
*Reason*: The VHDX file format is not fully compatible with UTM.  
*Workaround*: [Convert the file to QCOW2](https://github.com/utmapp/UTM/wiki/Install%20Windows%20ARM64%20on%20Apple%20M1#system-drive-gets-corrupted) before importing it into UTM.

### [Windows 64-bit guest OS crashes with BSOD on Intel Mac](https://github.com/utmapp/UTM/issues/2368)

*Issue*: Windows guest in a UTM VM with system `x86_64` crashes with BSOD `DRIVER IRQL LESS OR EQUAL` while installing.  
*Reason*: The virtualization used by UTM is not perfect.  
*Workaround*: Install a 32-bit version of Windows or [use slower emulation](https://github.com/utmapp/UTM/issues/2368) to run your VM.

### Problems on macOS Monterey (Beta)

Monterey is not supported by UTM yet. There will be an [update](https://github.com/utmapp/UTM/releases) at some point, which might take some time to become available even after macOS Monterey is released.

### If the VM Crashes soon after being started, it might even crash after the desktop of the guest is shown or while installing the OS from the iso file

If you see the error similar to  "vmx_write_mem: mmu_gva_to_gpa ffff926cbd201000 failed" in your logs then you must manually specify the CPU model which most closely matches the mac's. Run this on the mac host -  ``sysctl -a | grep machdep.cpu.brand_string`` and then you should see the CPU type of the machine. For me it is, "machdep.cpu.brand_string: Intel(R) Core(TM) i7-9750H CPU @ 2.60GHz" . In UTM go to the System tab and click "Show Advanced Settings". On there find your particular CPU type and select it. Click Save and start the VM again. This should fix the issue. Note that when the VM crash it might incorrectly display the reason for the crash to be "Please use disable-ticketing=on instead" and the debug log explains why -  "the short-form boolean option 'disable-ticketing' is deprecated". But this isn't the cause of the crash so can be safely ignored. 