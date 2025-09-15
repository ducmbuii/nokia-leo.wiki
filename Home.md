> [!NOTE]
> A copy of this page can be found on BananaHackers Wiki at https://wiki.bananahackers.net/devices/nokia/nokia-leo.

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