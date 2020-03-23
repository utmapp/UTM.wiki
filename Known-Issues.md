Please check [the issues page](https://github.com/utmapp/UTM/issues) for all known issues and to report a new issue. Below is a list of current "major" issues and workarounds.

### [App freezes/white screen on launch](https://github.com/utmapp/UTM/issues/32)

Usually happens if you kill the app and launch it again. Or if the app crashes and you try to launch it again. This is an iOS bug and requires a device restart.

### [Crash on VM launch](https://github.com/utmapp/UTM/issues/95)

**Some resigning services and app improperly signs UTM. AppCake is an example of this.** Use another app/service to resign. If you’re running a jailbroken device you do not need to resign the .ipa release and can install it directly. [More details here.](https://getutm.app/install/)

### No network connection

You need to manually set the DNS server on the guest VM to 8.8.8.8 or some other DNS server. If you’re running an old OS like Windows XP you won’t be able to access most web sites because they do not support older TLS versions. Also `ping` does not work on any VM. 