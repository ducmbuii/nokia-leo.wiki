> [!NOTE]
> A copy of this page can be found on BananaHackers Wiki at https://wiki.bananahackers.net/devices/nokia/nokia-leo.

## Differences between US/CN and international models

North America (US, TA-1324) and Mainland China (CN, TA-1287) versions are customised differently from other 6300 4Gs to comply with local regulations.

TA-1324, approved by the three major US carriers, Verizon, AT&T and T-Mobile, only works on LTE bands 2, 4, 5, 12, 17, 66 and 71. Its modem does not cover global LTE bands (e.g. band 1, 3 and 7), so you may have trouble making or receiving calls and texts overseas. It lacks [band 13], which Verizon primarily uses for VoLTE and coverage in rural area. Other models are also barely compatible with US networks, with only band 5 shared across all; except TA-1307 which also shares LTE band 2 and 4.

On the TA-1324, you can only select English (US), español (US), Français (CA) and Português (BR) as display languages.

On the TA-1287, you cannot set Google as a search engine (Baidu is set as default). WhatsApp, Facebook, YouTube, Google Maps and Google are not pre-installed, though you can get the former two from KaiStore.

Although you can still install third-party apps on TA-1324 as with the other variants, rooting is currently not possible as it is signed with a different PK_HASH signature for EDL handshake. This requires a separate programmer which we don't have in archive. Without root access, you can use [AppBuster] to hide unwanted apps from the application list instead.

## Secret codes

> [!TIP]
> Save these codes as contacts or as Speed Dial entries for quick use later. Dial and press Call to activate a code when it shows in the suggestion list.

- `*#*#33284#*#*` (`*#*#debug#*#*`): Toggle debugging mode, allowing the phone to be debugged over ADB and DevTools. A bug icon will appear in the status bar letting you know debugging mode is on. Debugging mode can also be activated under Settings, Device, Developer, Debugger, ADB and DevTools.
- `*#06#`: Display the 15-digit [International Mobile Equipment Identity numbers] or IMEI(s) to uniquely identify a cell phone on GSM networks. **Do not modify, delete or show these numbers to anyone else**: invalid or duplicated IMEI(s) will prevent you from receiving cellular signals or even get you into legal trouble.
- `*#0606#` (TA-1324 only): Display the 14-digit [Mobile Equipment Identifier numbers](https://en.wikipedia.org/wiki/Mobile_equipment_identifier) or MEID(s) to uniquely identify a cell phone on CDMA networks. Note that this only applies to US models; on international models the MEIDs would be invalid (all zeroes) and therefore this code does nothing.
- `*#0000#`: Display device information, including firmware version, build date, model number, regional variant and CUID.
- `*#33#` (call): Check the [Call barring] service status from carrier, which is used to block or whitelist calls, whether incoming or outgoing, domestic or international. Requires a 4-digit passcode. To toggle this feature, go to *Settings*, *Network &amp; Connectivity*, *Calling*, *Call barring*.
- `*#43#` (call): Check the [Call waiting] service status from carrier. To toggle this feature, go to *Settings*, *Network &amp; Connectivity*, *Calling*, *Call waiting*.
- `*#*#372733#*#*` (`*#*#draped#*#*`): Open KaiOS MMI Test, an internal tool used by OEMs to test the hardware components of a KaiOS device. Tests are done automatically or manually, and include LCD backlight, T9 keyboard, camera, LED flash, RTC, speaker, microphone, vibrator, 3.5mm audio jack, SIM trays, Wi-Fi, Bluetooth, NFC, microSD and microUSB slots.
  - In the manual speaker test, you may hear some English and Chinese dialog from a female speaker, which transcribes to: *Hello. Please dial 110 for police, 119 for fire, 120 for ambulance, 122 for traffic accidents, and dial area code before 112 for six full obstacles (?).* 110 and 119 are the emergency numbers for police and fire department services in Japan, although the ambulance service is also 119, not 120.

### Codes that don't work

- `*#07#`: Check the `ro.sar.enabled` boolean property, if true check the current SAR level and display SAR-related health and safety information.
- `*#1219#`: Clear all userspace customizations, presumably for in-store display.
- `*#091#` (on)/`*#092#` (off): Toggle auto-answering on incoming call. You can also turn this on under Device Settings in WebIDE.
- `*#2886#` (`*#auto#`): Should also open KaiOS MMI Test interface.
- `*#8378269#` (`*#testbox#`) **OR** `*#*#2637643#*#*` (`*#*#android#*#*`): Open Testbox engineering menu to test hardware components, this menu can be manually opened using [Luxferre's CrossTweak](https://gitlab.com/suborg/crosstweak).
- `###2324#` (`###adbg#`): Open a menu which allows toggling Qualcomm diagnostic mode for fixing null/invalid IMEI or baseband via QPST.
- `*#*#212018#*#*`: Toggle privileged access, including elevated ADB shell access to the phone.
- `*#7223#` (`*#race#`): Display internal firmware build and boot image versions.
- `*#*#0574#*#*` (`*#*#0lri#*#*`): Open LogManager utility which allows you to fully enable ADB and DevTools on Spreadtrum devices.
- `*#573564#` (`*#jrdlog#`): Open T2M Log (jrdlog), a stripped-down LogManager interface.
- `*#1314#`: Switch the `auto.send.crash.sms` property, whose purpose is still unknown.

## Special boot modes

To exit and restart back to the normal mode, remove and re-insert the battery, or type and execute the commands provided for each mode.

### Recovery mode

Press and hold the Power button on the top of the phone and the <kbd>*</kbd> key while the phone is powered off, or type and execute `adb reboot recovery` while the phone is in debugging mode and connected to a computer. Use D-Pad Up and Down keys to move between options, and press the Power button on the top (not the center <kbd>OK</kbd> key) to select.

Default recovery interface only allows you to factory reset the phone and start fresh by wiping `/userdata` and `/cache`, view boot and kernel logs should the operating system fails to start, and install patches with `adb sideload` or from SD card. Using EDL mode, you may be able to replace the default recovery interface with a custom one for more features, such as ADB support.

> [!TIP]
> `/recovery` partition has the same 32.0 MB (32,768 KB) size as `/boot`, meaning that you can replace `/recovery` with a copy of `/boot` for booting into KaiOS, and reserve `/boot` for i.e. installing other operating systems such as postmarketOS.

### Fastboot mode

`fastbootd` is a component of the Android bootloader. It allows you to write system partitions in situations where your phone cannot boot normally, or execute manufacturer-specific operations with `fastboot oem` commands, e.g. unlocking the bootloader to flash custom ROMs.

On the 6300 4G, it is only accessible and will automatically kick in when both `/boot` and `/recovery` are corrupted; to manually activate this mode, use `dd` to wipe both partitions with zeroes. In this mode, the phone only shows a still of the boot splash &mdash; the white Nokia logo on a black background.

From here, to interact with the interface, you need to connect your phone with an USB cable, and use the `fastboot` CLI tool on your computer: 

* On macOS and Linux, `fastboot` should be included in the `android-tools` package, which you can install from Homebrew or from your operating system's package manager;
* On Windows, you can get `fastboot` from the [Android SDK Platform Tools package]; you may also need to download and install [Google's generic Fastboot driver] for your computer to detect your phone in Fastboot mode (right-click the `android_winusb.inf` file and click Install; requires admin rights).
	* Otherwise, open Device Manager (<kbd>Win</kbd> + <kbd>R</kbd> `devmgmt.msc`) and look for an `Android` device with an exclamation mark, right click and select *Install Driver...*, *Browse my computer for drivers*, *Let me pick from a list of device drivers on my computer*, *Have Disk...* and select the INF file. 
	* Once the driver is installed, you should see your phone in the list as `Android Bootloader Interface`.
  
Once done, you can exit Fastboot mode with `fastboot reboot`. 

For a list of commands commonly found in the Fastboot interface, see the [Android/Fastboot entry on Gentoo Linux Wiki]. Not all commands can be used on the 6300 4G.

### EDL mode

Press and hold the Power button on the top of the phone and both the <kbd>*</kbd> and <kbd>#</kbd> keys until the phone vibrates, or type and execute `adb reboot edl` while the phone is in debugging mode and connected to a computer. Boots into a black screen.

In this mode, you can read and overwrite the partition table at the manufacturer level, over Qualcomm's proprietary Sahara or Firehose (QD-9008) diagnostic protocol. Interacting with the phone requires a digitally-signed MBN/ELF programmer file specifically made for the device, and a middle-man program such as QFIL or `edl.py`.

An EDL programmer for the non-US variants of 6300 4G (other than TA-1324) can be found on [BananaHackers' EDL archive website] with hardware ID 0x009600e100420029. TA-1324 variant has been signed with a different PK_HASH and needs a different firehose loader which we currently don't have in archive.

### UART debugging testpoint

[As discovered by atipls on Discord and @Llixuma], on the mainboard of the 6300 4G, there are 3 UART testing points: TX, RX and GND just above the SIM2 slot. Shorting TX at 1.8V and GND takes you to Fastboot mode and the Linux terminal interface.

![Mainboard of a TA-1307 Nokia 6300 4G, with the red arrow pointing to three gold contacts in the middle of the board](https://github.com/bmndc/nokia-leo/raw/docs/assets/images/testpoint.png)

By default, KaiOS's Linux kernel disables the UART testpoints; logs from UART testpoints will stop once the kernel kicks in. To read the full output from UART, compile the Linux kernel from HMD's open-sourced kernel release with `LEO_defconfig` flag (not `LEO_defconfig-perf`).

## Sideloading and debugging third-party applications

**This device is debug-enabled.** You can install and debug any apps from any outside sources as you wish, however, you cannot install apps with 'forbidden' permissions (`embed-apps`, `embed-widgets` and `engmode-extension`) or debug apps that come with the phone using DevTools without elevated access.

To turn on debugging mode on the 6300 4G, dial `*#*#33284#*#*`. You should see a bug icon in the status bar letting you know ~~your phone has bugs inside~~ you’re in debugging mode, and you're good to go. You can also activate debugging mode by allowing ADB and DevTools access under Debugger in [the hidden Developer menu].

Dial the code again to exit debugging mode. *Tip: You can save the code and add it as one of the speed dial contacts.*

Note that on-device sideloading no longer works on this phone. `navigator.mozApps.mgmt.import` API, which OmniSD, Wallace Toolbox and other Gerda-related apps rely on to install apps on-device, has been removed in KaiOS 2.5.2.2. OmniSD's Privileged factory reset feature, nonetheless, can be used after achieving permanent root to gain privileged userspace session.

## Source code

Source code for B2G, the Linux 4.9 kernel and some libraries licensed under GNU GPLv2 used in the OS is available in the [`leo-v20` branch] and the [`sparkler-v20` branch] of this repository. Please note that the source files do not include proprietary code from third-party vendors (such as Gaia app forks by the KaiOS team), and thus they cannot be used to re-compile KaiOS.

## See also

- [Nokia 6300 4G product page] on Nokia Mobile's website
- [Nokia 6300 4G review] by PC Magazine
- [Discussion: Nokia 6300 4G and Nokia 8000 4G] on 4PDA Forum (in Russian)
- [Nokia 8000 4G and Nokia 6300 4G general discussion thread] on BananaHackers Google Groups
- [Nokia 8000 4G rooting research thread] on BananaHackers Google Groups
- [Nokia 6300 4G (nokia-leo)] on postmarketOS Wiki
- [Affe Null's Bananian project repository], a Debian port for KaiOS devices

[band 13]: https://www.reddit.com/r/verizon/comments/14ro13g/how_important_is_band_13/
[AppBuster]: https://github.com/bananahackers/AppBuster
[International Mobile Equipment Identity numbers]: https://en.wikipedia.org/wiki/International_Mobile_Equipment_Identity
[Mobile Equipment Identifier numbers]: https://en.wikipedia.org/wiki/Mobile_equipment_identifier
[Call barring]: https://www.communityphone.org/blogs/call-barring
[Call waiting]: https://en.wikipedia.org/wiki/Call_waiting
[Luxferre's CrossTweak]: https://gitlab.com/suborg/crosstweak
[Android SDK Platform Tools package]: https://dl.google.com/android/repository/platform-tools-latest-windows.zip
[Google's generic Fastboot driver]: https://dl.google.com/android/repository/usb_driver_r13-windows.zip
[Android/Fastboot entry on Gentoo Linux Wiki]: https://wiki.gentoo.org/wiki/Android/Fastboot
[BananaHackers' EDL archive website]: https://edl.bananahackers.net/loaders/8k.mbn
[As discovered by atipls on Discord and @Llixuma]: https://discord.com/channels/472006912846594048/539074521580437504/1155993357206700205
[the hidden Developer menu]: https://wiki.bananahackers.net
[`leo-v20` branch]: https://github.com/bmndc/nokia-leo/tree/leo-v20
[`sparkler-v20` branch]: https://github.com/bmndc/nokia-leo/tree/sparkler-v20
[Nokia 6300 4G product page]: https://www.nokia.com/phones/en_int/nokia-6300-4g
[Nokia 6300 4G review]: https://www.pcmag.com/reviews/nokia-6300-4g
[Discussion: Nokia 6300 4G and Nokia 8000 4G]: https://4pda.to/forum/index.php?showtopic=1009510
[Nokia 8000 4G and Nokia 6300 4G general discussion thread]: https://groups.google.com/g/bananahackers/c/jxEC3RVMYvI
[Nokia 8000 4G rooting research thread]: https://groups.google.com/g/bananahackers/c/8lCqP15zHXg
[Nokia 6300 4G (nokia-leo)]: https://wiki.postmarketos.org/wiki/Nokia_6300_4G_(nokia-leo)
[Affe Null's Bananian project repository]: https://git.abscue.de/bananian/bananian