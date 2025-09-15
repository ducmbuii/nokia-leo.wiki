> [!NOTE]
> A copy of this page can be found on the BananaHackers Wiki at https://wiki.bananahackers.net/devices/nokia/nokia-leo.

## Sideloading and debugging third-party applications

**This device is debug-enabled.** You can install and debug any apps from any outside sources as you wish, however, you cannot install apps with 'forbidden' permissions (`embed-apps`, `embed-widgets` and `engmode-extension`, such as Wallace Toolbox) or debug apps that come with the phone using DevTools without elevated access.

To turn on debugging mode on the 6300 4G, dial `*#*#33284#*#*`. You should see a bug icon in the status bar letting you know ~~your phone has bugs inside~~ you’re in debugging mode, and you're good to go. You can also activate the debugging mode by allowing ADB and DevTools access under Debugger in [the hidden Developer menu].

Dial the code again to exit debugging mode. *Tip: You can save the code and add it as one of the speed dial contacts.*

Note that on-device sideloading no longer works on this phone. `navigator.mozApps.mgmt.import` API, which OmniSD, Wallace Toolbox and other Gerda-related apps rely on to install apps on-device, has been removed starting with KaiOS 2.5.2.2. OmniSD's Privileged factory reset feature, nonetheless, can be used after achieving permanent root to gain privileged userspace session.

## Source code

Source code for B2G, the Linux 4.9 kernel and some libraries licensed under GNU GPLv2 used in the OS, which HMD [previously released for the 6300 4G] and 8000 4G, is available in the [`leo-v20` branch] and the [`sparkler-v20` branch] of this repository. Please note that the source files do not include proprietary code from third-party vendors (such as Gaia app forks by the KaiOS team), and thus they cannot be used to re-compile KaiOS.

## See also

- [Nokia 6300 4G product page] on Nokia Mobile's website
- [Nokia 6300 4G review] by PC Magazine
- [Discussion: Nokia 6300 4G and Nokia 8000 4G] on 4PDA Forum (in Russian)
- [Nokia 8000 4G and Nokia 6300 4G general discussion thread] on BananaHackers Google Groups
- [Nokia 8000 4G rooting research thread] on BananaHackers Google Groups
- [Nokia 6300 4G (nokia-leo)] on postmarketOS Wiki
- [Affe Null's Bananian project repository], a Debian port for KaiOS devices

[the hidden Developer menu]: https://wiki.bananahackers.net
[previously released for the 6300 4G]: https://nokiaphones-opensource.azureedge.net/download/phones/Nokia_6300_4G_20.00.17.01_OSS.tar.gz
[`leo-v20` branch]: https://github.com/bmndc/nokia-leo/tree/leo-v20
[`sparkler-v20` branch]: https://github.com/bmndc/nokia-leo/tree/sparkler-v20
[Nokia 6300 4G product page]: https://www.nokia.com/phones/en_int/nokia-6300-4g
[Nokia 6300 4G review]: https://www.pcmag.com/reviews/nokia-6300-4g
[Discussion: Nokia 6300 4G and Nokia 8000 4G]: https://4pda.to/forum/index.php?showtopic=1009510
[Nokia 8000 4G and Nokia 6300 4G general discussion thread]: https://groups.google.com/g/bananahackers/c/jxEC3RVMYvI
[Nokia 8000 4G rooting research thread]: https://groups.google.com/g/bananahackers/c/8lCqP15zHXg
[Nokia 6300 4G (nokia-leo)]: https://wiki.postmarketos.org/wiki/Nokia_6300_4G_(nokia-leo)
[Affe Null's Bananian project repository]: https://git.abscue.de/bananian/bananian