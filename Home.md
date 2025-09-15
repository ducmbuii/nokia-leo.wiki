> [!NOTE]
> A copy of this page can be found on BananaHackers Wiki at https://wiki.bananahackers.net/devices/nokia/nokia-leo.

## Don't buy a counterfeit

By the time you're reading this, the 6300 4G has been well past its lifespan on the shelves, and HMD no longer produces it for sale. So if you were to buy the phone right now, you will most likely buy an used or refurbished version (a brand-new, genuine 6300 4G is considered <abbr title="Super Super Super Rare">SSSR</abbr>, if I may say so).

However, if you do a quick search on eBay, Shopee and [other online shopping sites] across North America, Europe and Southeast Asia, you may see hundreds of listings of used 6300 4G in various conditions.

While the listings seem to look identical, many of those are NOT genuine but are knock-offs with [terrible build quality] and user experience.

- Brand-new KaiOS phones, even when off the shelves, don't cost less than 2/3 of their retail prices.
- HMD has [never sold 2G-only version of any of its KaiOS devices] in its official capacity. All KaiOS phones from HMD are well-equipped with 4G LTE, Wi-Fi and Bluetooth. KaiOS devices are required to have 3G at minimum.
- If the seller only uploaded generic photos showing the phone's exterior, ask for some additional photos of the box it came in. A genuine phone's box would show all its features on the fine print, as well as an information sticker indicating its model number (which matches the device specification table above) and targeted regional market. Note: Check the model number on the packaging box with that on another information sticker under the battery, and when dialing `*#0000#` in the operating system!
- Look for signs of the phone running KaiOS and not MRE: KaiOS uses the distinct [Open Sans UI font] and vibrant, properly aligned UI elements. KaiStore and related services should be available at all time. It does NOT natively run Opera Mini 4.4 or other Java/MRE apps.

_Photos provided by [thurmendes on r/KaiOS Discord server] in June 2023 and various Reddit posts ([second], [third], [fourth])._

### About Kosher phones

Kosher is a category of devices whose software (sometimes hardware) is heavily modified to limit access, or even get rid of content and features deemed distracting or against religious values, while keeping other features and user interface almost identical to the original. Companies specializing in customizing Kosher phones exist, and you can easily come across Kosher phone listings on eBay advertising as productivity and focus improvement tools.

As the build and UI remain identical, it's difficult to tell Kosher phones and genuine ones apart. As of now, my key takeaways to differentiate them are:

- there might be logos embedded on hardware and/or splash screen displayed on the boot sequence to indicate a Kosher phone (original only shows 'enabled by KaiOS' followed by the Nokia logo and chime);
- Browser, KaiStore and other bloat games are missing even if you have an active cellular service; links in Messages don't work; options to manage KaiOS accounts in Settings are greyed out (depending on each variant, WhatsApp and APIs it relies on might go missing or be intentionally left in);
- no options to toggle ADB and DevTools access: dialing `*#*#debug#*#*` triggers nothing; cannot boot into Recovery mode; getting access to EDL mode varies

Kosher is indeed a great way to make your phone truly basic, but HMD already offers more basic phones with 4G in their feature phone lineup, so the choice is yours. **Double-check the description and pictures of the listings before you buy.**

_Photo provided by nuxx on r/KaiOS Discord server in October 2021._

## Differences between US/CN and international variants

North America (US, TA-1324) and Mainland China (CN, TA-1287) versions are customised differently from other 6300 4Gs to comply with local regulations.

TA-1324, approved by the three major US carriers, Verizon, AT&T and T-Mobile, only works on LTE bands 2, 4, 5, 12, 17, 66 and 71. Its modem does not cover global LTE bands (e.g. band 1, 3 and 7), so you may have trouble making or receiving calls and texts overseas. It lacks [band 13], which Verizon primarily uses for VoLTE and coverage in rural area. Other models are also barely compatible with US networks, with only band 5 shared across all; except TA-1307 which also shares LTE band 2 and 4.

On the TA-1324, you can only select English (US), español (US), Français (CA) and Português (BR) as display languages.

On the TA-1287, you cannot set Google as a search engine (Baidu is set as default). WhatsApp, Facebook, YouTube, Google Maps and Google are not pre-installed, though you can get the former two from KaiStore.

Although you can still install third-party apps on TA-1324 as with the other variants, rooting is currently not possible as it is signed with a different PK_HASH signature for EDL handshake. This requires a separate programmer which we don't have in archive. Without root access, you can use [AppBuster] to hide unwanted apps from the application list instead.

## Tips and tricks

- You can capture a screenshot by pressing both \* and # keys at the same time.
- If you want to have tactile responses for each keypress, go to Settings, Device, Accessibility and turn on Keypad vibration. _NOT recommend turning this setting on since the phone only has one mode of vibration, and it’s really strong, which could be annoying and could drain the battery as a rollercoaster._
- You don’t need a KaiOS account to use your phone or download apps from KaiStore, but you can create one in Settings, Accounts to use Anti-Theft features.
- To stop getting ad notifications from KaiStore, go to Settings, Personalization, Notices, App notices, Store and turn off Allow Notices. Then go to Store, Options, Settings & Account, Show rich content and select Do not show. Or to block KaiAds altogether, add `ssp.kaiads.com` in your Wi-Fi routers' blacklist or [the system's `hosts` file]. Note that this might prevent you from installing certain apps from KaiStore like WhatsApp.
- Speed Dial lets you call a contact quickly by pressing and holding a number key from 2 to 9 on the homescreen. To assign a contact to a number key, press and hold an unset key on the homescreen or go to Contacts, Options, Settings, Set Speed Dial Contacts. You can also change your voicemail number in the same menu.
    - _ICE (In Case of Emergency) Contacts, however, is an useless feature on this phone, since there's basically no way to activate it. On devices with side button like the Nokia 2720 Flip, you could hold or double-press the side button to trigger SOS Call._
- You can use a GIF as your homescreen wallpaper, but it will drain your battery faster.
- If you prefer a different layout than the default 3-by-3 grid view, you can choose Options, List view/Single view and rearrange the items as you like.
- Readout is a hidden accessibility feature for blind and visually-impaired users, which reads the focused content on your screen and your selection out loud. To toggle Readout, turn on debugging mode on the phone and connect it to a WebIDE session (see [Sideloading and debugging third-party applications]), then toggle the `accessibility.screenreader` Device Settings boolean flag. _This feature might not work well with some third-party apps which have unlabelled buttons._

## Known issues

- While HMD claimed the shell as being made from "durable" polycarbonate and glossy plastic finish, I quickly discovered that the phone is susceptible to scratches if you're not careful. Not as serious as the plastic back panel of the 2720 Flip, but consider getting a protective case for peace of mind.
- Be gentle when opening the back panel: if you open it too often or put too much force, the clips holding the panel might be stressed and quickly break.
  - _Note that phone shutting itself down or not receiving any power usually come down to loose or dirty battery connectors or charging port, and not software problem. Happened to me once, got the phone repaired for less than $10._
- Decent speaker, but can be muffled on strong bass. Audiophiles look elsewhere; while this phone has a 3.5mm headphone jack and supports playing FLAC files though third-party audio players, it isn't a direct Sony Walkman replacement.
- Keypad frequently registers multiple or no keypresses instead of single ones, partly due to the small keypad design with only enough space for fingernails, and keypress timeout interval in `keyboard.gaiamobile.org` being too short. [BananaHackers' guide on fixing the keypad speed] may help
- Battery drains quickly (from 3–5 days of 4G standby to about 18 hours, or 2 hours in active usage) if you leave Wi-Fi or mobile data on, e.g. to be notified of incoming WhatsApp messages. Turn them off if you don't plan to use Internet connection, and turn them on periodically to check for notifications.
- A-GPS fails to lock your current position on 4G LTE, possibly due to interferences with TDD bands. A workaround is to switch to 2G/3G to get GPS signal: Settings, Mobile network & data, Carrier - SIMx, Network type, 3G/2G. Might be a major issue for those in the US where 2G/3G have been shut down.
- RAM optimizations leading to the phone joining Doze deep sleep and aggressive background task killing after a few minutes, making opening or exiting apps horribly slow, and notifications—including incoming WhatsApp calls—being delayed.
  - Wi-Fi hotspot will also stop transmitting data packets with your other devices when you put the phone into sleep. _As a workaround, you can have [a playlist of silent MP3s played in background] to prevent the phone from Doze sleep._
  - _This can be permanently mitigated by modifying startup scripts in /boot to disable the Low Memory Killer module, which will be mentioned in [Manual patching with Android Image Kitchen] below._
- Predictive typing mode doesn't last between inputs, meaning if you switch between input boxes, it'll return to the normal T9 mode. To override this, modify `keypad.js` in `keyboard.gaiamobile.org`, set `this.isT9Enabled=true` and priotise T9 in the typing mode list (kudos to [mrkisl in r/KaiOS Discord server])
- On certain network providers where this phone isn't yet certified, such as Jio Reliance in India, you might [temporarily mute yourself on phone calls with VoLTE/VoWiFi enabled]. Putting yourself on hold and off does ease the problem.
- Normally, you can wake up the phone from sleep by either pressing the Power, Volume up or Volume down buttons, regardless of whether lock screen is in place or not. On this phone there are no volume buttons, but some of their functions, such as triggering boot modes or waking the phone up, are mapped to \* and # respectively. This can be problematic as those keys are located close to the bottom edge of the phone and can be randomly mashed if you store the phone in your front pockets, leading to [unintended screenshots].
- If you forgot your lockscreen passcode (not SIM or Anti-Theft ones), you can [bypass it] by holding down the top Power button, then select _Memory Cleaner → Deep Memory Cleaning_.
- _According to reports from GSMArena and Reddit, some call and text entries may not be registered in the log. I haven't been able to replicate this during my usage however, could be related to other mentioned issues._

### KaiOS-specific

- If you're setting up the phone for the first time with no SIM card, pre-installed apps such as WhatsApp, Facebook and Google apps may not appear in the app list or in KaiStore. After popping in a SIM, those apps will show up as normal.
  - _KaiStore will show up in all circumstances, regardless of whether there's a SIM card inserted or not._
- WhatsApp: Upon getting the confirmation code needed to set up, you may be indefinitely stuck at Connecting WhatsApp... regardless of whether you're on Wi-Fi/mobile data or had a SIM in. Some suggested that pre-configuration files seem to have caused the issue and, in most cases, can be fixed with a factory reset.
  - _[Temporarily putting your SIM in another phone to receive the code] may help as well._
- Since this phone features outdated Gecko 48.0a1 from 2016, without optimizations and new web technologies, some websites like Instagram and Uber refuse to load and the overall performance is unbearable. _Performance issues have been addressed on later versions, with the use of new Gecko, Gonk layer, ECMAScript 2021 and modern features like WebRender._
  - Built-in apps, such as Call logs, Contacts or Music, are written in performance-intensive React and not optimized, causing slow rendering and system lags if you store a large number of contacts, call logs, audio files or other items in a list.
  - _If you're a developer, check out Tom Barrasso's KaiOS.dev blog post [KaiOS App Optimization Tips]._
- No built-in Widevine DRM decoders, which means the phone is NOT capable of playing DRM-protected content from e.g. Spotify
- Sending text messages don't automatically convert to MMS in group chats. You'll have to add a message subject or file attachment before sending to manually do so, otherwise your message will be sent separately to each individual in the thread. Receiving works flawlessly. _Group messaging over MMS has been properly implemented as a feature on later versions._
- If the Clock app is killed, alarms might be delayed, unable to go off or go off unexpectedly at the wrong time, even when the system clock is set correctly. Before going to bed, keep the Clock app on by locking the phone or closing the app only with the Back key AND not the End call key.
  - For context, alarms set in the Clock app and some app notifications use the system in-built Alarm API, which should be always active in the background and not rely on whether the application itself was closed or not. But for some unknown reasons—likely due to optimisation issues, see above—the API does not run at the registered time. _TODO: connect the phone to a computer, run `adb logcat` and read through the system logs!_
  - _If you're a developer, alternatives to Alarm API can be found on Tom Barrasso's KaiOS.dev blog post [Running in the Background on KaiOS]._
- Photos larger than 6000-by-4000 in size cannot be opened in the Gallery app due to restrictions in place preventing memory constraints. As a workaround, you can download [FabianOvrWrt's Explorer] and [mochaSoft Aps' Photo Zoom] from KaiStore to view them instead.
- Built-in File Manager app doesn't show folders in the internal storage other than pre-configured ones (audio, music, photos, books, videos, DCIM, downloads, others). This is [hardcoded within its code] as a measure to hide system files (such as DIC files for storing added T9 words), but can be easily misused. _To browse the entire internal storage, use third-party file managers from KaiStore, or turn on Settings, Storage, USB Storage and connect to a computer._
- Built-in email, calendar and contact syncing with Google account may completely fail at times. You should use IMAP and import contacts instead.
  - In December 2021, in order to [replace the expired Let's Encrypt root certificate DST Root CA X3 with the newer ISRG Root X1], KaiOS Technologies issued a Service Update via KaiStore to all active KaiOS devices. This caused the Contacts app on some phones, notably HMD/Nokia KaiOS phones and Alcatel MyFlip 2, to [freeze on open]. In some cases, apps such as E-Mail, Calendar and Settings freezed as well, and Google accounts configured in the Settings app couldn't be removed. As a fix, people were advised to factory reset their affected devices. See [openGiraffe's guide to properly update the certificates]
  - _If you miss T9 fuzzy search in Contacts app, there's a port called [FastContact] by Luxferre that you can sideload to use as an alternative._
  - E-Mail app lacks many crucial enterprise features, such as OAuth2 secure sign-in.
  - Speaking of built-in Calendar app, if you manage to sync your Google account with the phone, only the calendar _with your email address as its name_ will sync.
- Pairing with certain Bluetooth devices, such as car stereos, may fail on authentication process.
  - _As a workaround, after matching the PIN codes, quickly turn Bluetooth on the phone off and on again._ (mrkisl on r/KaiOS Discord server)
  - KaiOS does not support Bluetooth input accessories like keyboards and mices. If you were to pair them, they would be recognised as regular Bluetooth devices but the OS would not accept any input.
- You cannot change message alert tone or alarm tone on the phone other than the defaults provided. This is because both are not managed by the system, but by the Messages and Clock app themselves. To change them, you'll have to use ADB to pull `sms.gaiamobile.org` and `clock.gaiamobile.org` from `/system/b2g/webapps`, extract, edit the audio files and repackage the apps, then push them back under `/data/local/webapps` and edit the `basePath` in `/data/local/webapps/webapps.json` to reflect the change (see [BananaHackers' guide] for instructions)
- D-Pad shortcuts and app shortcuts in the carousel menu (when you press Left on the home screen) are not customizable. _The former has been addressed on later versions_, but to change them on this phone you'll have to edit `launcher.gaiamobile.org`.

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

- On macOS and Linux, `fastboot` should be included in the `android-tools` package, which you can install from Homebrew or from your operating system's package manager;
- On Windows, you can get `fastboot` from the [Android SDK Platform Tools package]; you may also need to download and install [Google's generic Fastboot driver] for your computer to detect your phone in Fastboot mode (right-click the `android_winusb.inf` file and click Install; requires admin rights).
  - Otherwise, open Device Manager (<kbd>Win</kbd> + <kbd>R</kbd> `devmgmt.msc`) and look for an `Android` device with an exclamation mark, right click and select *Install Driver...*, *Browse my computer for drivers*, *Let me pick from a list of device drivers on my computer*, *Have Disk...* and select the INF file. 
  - Once the driver is installed, you should see your phone in the list as `Android Bootloader Interface`.
  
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
[EDL mode]: #edl-mode
[the system's `hosts` file]: https://ivan-hc.github.io/bananahackers/ADBlock.html
[CrossTweak]: https://gitlab.com/suborg/crosstweak
[BananaHackers' guide on fixing the keypad speed]: https://ivan-hc.github.io/bananahackers/fix-the-keypad-speed.html
[a playlist of silent MP3s played in background]: https://www.reddit.com/r/KaiOS/comments/15slovs/nokia_6300_4g_hotspot_drops_problem_workaround
[temporarily mute yourself on phone calls with VoLTE/VoWiFi enabled]: https://www.reddit.com/r/KaiOS/comments/15g5vo6/nokia_6300_4g_phone_calls_not_working_properly
[bypass it]: https://www.youtube.com/watch?v=0vTcQ_vY9LY
[unintended screenshots]: https://www.reddit.com/r/KaiOS/comments/vjnz83/screenshotting_every_time_i_sit_down_or_pedal_my
[KaiOS App Optimization Tips]: https://kaios.dev/2023/04/kaios-app-optimization-tips/
[arma7x's K-Music]: https://github.com/arma7x/kaimusic
[Running in the Background on KaiOS]: https://kaios.dev/2023/10/running-in-the-background-on-kaios/
[mrkisl in r/KaiOS Discord server]: https://discord.com/channels/472006912846594048/539074521580437504/1192583057115463690
[FabianOvrWrt's Explorer]: https://github.com/FabianOvrWrt/kaios-freshapps
[mochaSoft Aps' Photo Zoom]: https://www.kaiostech.com/store/apps/?bundle_id=dk.mochasoft.photozoom
[hardcoded within its code]: https://discordapp.com/channels/472006912846594048/472144586295345153/1173300055361458257
[replace the expired Let's Encrypt root certificate DST Root CA X3 with the newer ISRG Root X1]: https://letsencrypt.org/docs/dst-root-ca-x3-expiration-september-2021
[openGiraffe's guide to properly update the certificates]: https://opengiraffes.top/en/manually-import-new-root-ca/
[freeze on open]: https://www.reddit.com/r/KaiOS/comments/rawcu5/my_contacts_app_does_not_work
[FastContact]: https://gitlab.com/suborg/fastcontact
[BananaHackers' guide]: https://ivan-hc.github.io/bananahackers/clock-alarms.html#h.unmy3yif91xs
[Temporarily putting your SIM in another phone to receive the code]: https://www.reddit.com/r/KaiOS/comments/17rgyw5/comment/k8krpcd/?context=3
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