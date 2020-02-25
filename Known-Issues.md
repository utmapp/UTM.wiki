Please check [the issues page](https://github.com/utmapp/UTM/issues) for all known issues and to report a new issue. Below is a list of current "major" issues and workarounds.

### [App freezes/white screen on launch](https://github.com/utmapp/UTM/issues/32)

Usually happens if you kill the app and launch it again. Or if the app crashes and you try to launch it again. This is an iOS bug and requires a device restart.

### [Random crash as soon as you start a new VM](https://github.com/utmapp/UTM/issues/23)

Some code issue in graphics call. Good issue to help debug if you want to contribute.

### [Random crash after using VM for a while](https://github.com/utmapp/UTM/issues/24)

Likely an out of memory error, which we currently do not handle. A workaround is to allocate less memory to the VM.

### Cannot boot Android

This issue also exists for qemu on OSX. Once it's fixed there, it should also work on iOS.

### Freeze during VM startup

Possible issue with qemu, just restart and try again. There's also an issue with QXL and dual-core configurations, so try using 1 core or 4 cores if freeze happens consistently.

### No mouse cursor

Server side mouse cursor has not been implemented yet. Your OS probably has the QXL driver installed. Either uninstall it (load the VM on a computer and uninstall the QXL graphics driver) or use another distro.

### No network connection

You need to manually set the DNS server on the guest VM to 8.8.8.8 or some other DNS server. If you’re running an old OS like Windows XP you won’t be able to access most web sites because they do not support older TLS versions. Also `ping` does not work on any VM. 