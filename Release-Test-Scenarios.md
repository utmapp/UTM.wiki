## Success Metrics
✔ Indicates success

❌ Indicates Critical Failure

⭕ Indicates Non-Critical Failure

🟡 Indicates Handled Failure

## Supported Platforms
Platform | Arch | Short Name | Supported OS | Level of Support | Supported Hardware
:-:|-|-|-|-|-
MacOS | x86 | intel | 11.0+ | Full Support | [Intel Devices listed here](https://support.apple.com/en-us/HT211238) and newer
MacOS | ARM | M1 | 11.0+ | Full Support |  [ARM Devices listed here](https://support.apple.com/en-us/HT211238) and newer
iOS | ARM | iOS | 11-13: Sideloaded <br/> 14.2, 14.3: Sideloaded A12+ <br/> 14.0, 14.1, 14.4+: Jailbroken | Full Support | [iOS Devices listed here](https://support.apple.com/en-us/HT209574) and newer
iPadOS | ARM | iPad |  11-13: Sideloaded <br/> 14.2, 14.3: Sideloaded A12+ <br/> 14.0, 14.1, 14.4+: Jailbroken | Full Support | [iPadOS Devices listed here](https://support.apple.com/en-us/HT209574) and newer

## Critical Tests
These must be run on all supported platforms.

Status Intel | Status M1 | Status iOS | Status iPad | Test Name  | Expected Behavior | Config | Failure Reasons
:-:|:-:|:-:|:-:|-|-|-|-
✔| ✔| ✔| ✔| Test Launching UTM | The App Launches Successfully | N/A | N/A
✔| ✔| ✔| ✔| Test Launching Arch Linux with default image | The OS Runs Successfully | N/A | N/A
✔| ✔| ✔| ✔| Test Launching Debian Linux i3 with default image | The OS Runs Successfully | N/A | N/A
✔| ✔| ✔| ✔| Test Launching Debian Linux LDXE with default image | The OS Runs Successfully | N/A | N/A
✔| ✔| ✔| ✔| Test Launching Debian Linux Minimal with default image | The OS Runs Successfully | N/A | N/A
✔| ✔| ✔| ✔| Test Launching Debian Linux Xfce with default image | The OS Runs Successfully | N/A | N/A
✔| ✔| ✔| ✔| Test Launching ReactOS 0.4.14 with default image | The OS Runs Successfully | N/A | N/A
✔| ✔| ✔| ✔| Test Launching Ubuntu 14.04 with default image | The OS Runs Successfully | N/A | N/A
✔| ✔| ✔| ✔| Test Launching Ubuntu 20.04 with default image | The OS Runs Successfully | N/A | N/A
✔| ✔| ✔| ✔| Test Launching Windows 10 with default image | The OS Runs Successfully | N/A | N/A
✔| ✔| ✔| ✔| Test Launching Windows 7 with default image | The OS Runs Successfully | N/A | N/A
✔| ✔| ✔| ✔| Test Launching Windows XP with default image | The OS Runs Successfully | N/A | N/A



## Important Tests
These tests should be run on Fully Supported Platforms given available time. Tests should use the `Debian 10.4 Custom i3` `.utm` file.

Status Intel | Status M1 | Status iOS | Status iPad |  Test Name  | Expected Behavior | Config | Failure Reasons
:-:|:-:|:-:|:-:|-|-|-|-
✔| ✔| ✔| ✔| Test attached Drives | The drive is recognized | TBD | N/A
✔| ✔| ✔| ✔| Test enabled Debug Logging | The Logging is received successfully | Settings>QEMU>Debug Logging>Enable | N/A

## Optional Tests

Status Intel | Status M1 | Status iOS | Status iPad |  Test Name  | Expected Behavior | Config | Failure Reasons
:-:|:-:|:-:|:-:|-|-|-|-
✔| ✔| ✔| ✔| Test USB Input on Windows XP | USB Input is functional | TBD | N/A
✔| ✔| ✔| ✔| Test Network Connection on Windows XP | Network Connection is functional | TBD | N/A
✔| ✔| ✔| ✔| Test Mouse on Windows XP | Mouse Input is functional | TBD | N/A
✔| ✔| ✔| ✔| Test Keyboard on Windows XP | Keyboard Input is functional | TBD | N/A
✔| ✔| ✔| ✔| Test Sound on Windows XP | Sound Output is functional | TBD | N/A

## Resources
### Gallery Operating Systems
Resource |  ARM64 | x64
-|-|-
Windows XP ISO |  N/A | [Gallery](https://mac.getutm.app/gallery/windows-xp)
Windows 7 ISO |  N/A | [Gallery](https://mac.getutm.app/gallery/windows-7)
Windows 10 ISO |  [Gallery](https://mac.getutm.app/gallery/windows-10-arm) | N/A
Debian 10.4 ISO | <table><tbody><tr><td>Custom i3</td><td>[Gallery](https://mac.getutm.app/gallery/debian-10-4-i3)</td></tr><tr><td>LDXE</td><td>[Gallery](https://mac.getutm.app/gallery/debian-10-4-ldxe)</td></tr><tr><td>Minimal</td><td>[Gallery](https://mac.getutm.app/gallery/debian-10-4-minimal)</td></tr><tr><td>Xfce</td><td>[Gallery](https://mac.getutm.app/gallery/debian-10-4-xfce)</td></tr></tbody></table> | N/A 
ArchLinux ISO | [Gallery](https://mac.getutm.app/gallery/archlinux-arm) | N/A
ReactOS 0.4.14 ISO |  N/A | [Gallery](https://mac.getutm.app/gallery/reactos-0-4-14)
Ubuntu Desktop 14.04 |N/A | [Gallery](https://mac.getutm.app/gallery/ubuntu-14-04)
Ubuntu Desktop 20.04 | [Gallery](https://mac.getutm.app/gallery/ubuntu-20-04) | N/A