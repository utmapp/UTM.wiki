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
✔| ✔| ✔| ✔| Test Launching Windows 98 with default image | The OS Runs Successfully | N/A | N/A
✔| ✔| ✔| ✔| Test Launching Windows XP with default image | The OS Runs Successfully | N/A | N/A
✔| ✔| ✔| ✔| Test Launching Windows 7 with default image | The OS Runs Successfully | N/A | N/A
✔| ✔| ✔| ✔| Test Launching Windows 10 with default image | The OS Runs Successfully | N/A | N/A
✔| ✔| ✔| ✔| Test Launching Arch Linux with default image | The OS Runs Successfully | N/A | N/A
✔| ✔| ✔| ✔| Test Launching Alpine Linux with default image | The OS Runs Successfully | N/A | N/A
✔| ✔| ✔| ✔| Test Launching Ubuntu 20.04.2.0 LTS with default image | The OS Runs Successfully | N/A | N/A


## Important Tests
These tests should be run on Fully Supported Platforms given available time

Status Intel | Status M1 | Status iOS | Status iPad |  Test Name  | Expected Behavior | Config | Failure Reasons
:-:|:-:|:-:|:-:|-|-|-|-
✔| ✔| ✔| ✔| Test attached Drives | The drive is recognized | N/A | N/A
✔| ✔| ✔| ✔| Test enabled Debug Logging | The Logging is received successfully | Settings>QEMU>Debug Logging>Enable | N/A

## Optional Tests

Status Intel | Status M1 | Status iOS | Status iPad |  Test Name  | Expected Behavior | Config | Failure Reasons
:-:|:-:|:-:|:-:|-|-|-|-
✔| ✔| ✔| ✔| Test USB Input on Windows XP | USB Input is functional | N/A | N/A
✔| ✔| ✔| ✔| Test Network Connection on Windows XP | Network Connection is functional | N/A | N/A
✔| ✔| ✔| ✔| Test Mouse on Windows XP | Mouse Input is functional | N/A | N/A
✔| ✔| ✔| ✔| Test Keyboard on Windows XP | Keyboard Input is functional | N/A | N/A
✔| ✔| ✔| ✔| Test Sound on Windows XP | Sound Output is functional | N/A | N/A

## Required Resources
### Operating Systems
Resource | AMD64 | ARM64
-|-|-
Windows 98 ISO | [dead link](link.com)
Windows XP ISO | [dead link](link.com)
Windows 7 ISO | [dead link](link.com)
Windows 10 ISO | [dead link](link.com)
MacOS ?? ISO | [dead link](link.com)
Arch ISO | [dead link](link.com)
Ubuntu Desktop 20.04.2.0 LTS | [AMD64](https://ubuntu.com/download/desktop/thank-you?version=20.04.2.0&architecture=amd64)