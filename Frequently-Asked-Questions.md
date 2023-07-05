*Taken from r/KaiOS Reddit wiki on 6 July 2023.*

## No-clue bugs

- Built-in Google account synchronization doesn't work ⇒ solution: only import your contacts and use IMAP to sync your email, use an alternative app like strukturart's greg to sync your calendar
- WhatsApp, Facebook and Google apps don't show up after setting up the phone ⇒ solution: put a SIM card in, if not you might have got a counterfeit
- Nokia 8000 4G/6300 4G: after updating to the latest KaiStore Service Update, the Contacts and Call logs apps freeze ⇒ solution: factory reset
- Nokia 2720 Flip/800 Tough: stuck on "Connecting WhatsApp" ⇒ solution: factory reset
- Nokia 2720 Flip/2760 Flip/2780 Flip: caller names may not be shown on the outside lid ⇒ solution: [change the numbers to international format](https://reddit.com/r/KaiOS/comments/11tcfdc/fixed_no_caller_id_shown_on_lid_of_nokia_2780)
- Alarms don't ring on time ⇒ solution: leave the Clock app on at all times
- ***Developer***: Firefox 59 for deploying with WebIDE is unable to open on the latest version of MacOS Ventura ⇒ solution: use [Waterfox Classic](https://classic.waterfox.net)) 

## General availability

### Has any KaiOS 3 devices come to markets outside the US yet?

**NO.** But you can import one unlocked, such as the Nokia 2780 Flip, on Amazon or eBay and it'll work with European LTE bands, with full call, message and data support, as confirmed by u/JoTheShmo, u/canegiallodoppiacoda and u/FarCaptain7820.

Do note that the phone is specifically tailored to the US market, so you'll have to live with the limited [display](https://reddit.com/r/KaiOS/comments/109bmh7/nokia_2780_languages/) and [T9 predictive](https://reddit.com/r/KaiOS/comments/10de9z0/unlocked_nokia_2780_works_with_europe_carriers_at/) languages of English (US) and Español (Spanish – US).

There's also been some [news from the Japanese publishing company ASCII](https://reddit.com/r/KaiOS/comments/13mne1p/new_device_on_kaios_31), who got in contact with Orbic's EVP Global Strategy and Operations Danny Adamopoulos at CES 2023, that Orbic will bring their Verizon's Journey V to Japan with KaiOS 3.1 instead of AOSP.

If you have more information, please notify me and I'll update this ASAP.

### Can I update my KaiOS 2.5 phone to KaiOS 3, or any newer versions of KaiOS? If so, when can I expect an update?

**NO.** While it's technically possible to port some of the latest features in later KaiOS versions to older ones, some new stuff in each version need older phone hardware to be reworked to adapt (i.e. v3 updated and completely redesigned its Android 10 Gonk layer, changing how the phone hardware can interact with the operating system).

Adapting to any of these changes means some maintenance costs and efforts for OEMs, which is not economical considering how little KaiOS phones cost.

> There's test & validation cost on the OEM side, then support cost (because some updates fail), sometimes indeed some carrier cost. (...) That [update to KaiOS 3] requires chipset vendors and OEM development and QA, [all of which are] very hard to justify on low margin products.
> 
> — Fabrice Desré, Chief Architect of KaiOS Technologies ([source](https://discord.com/channels/472006912846594048/472006912846594050/906408683339124756))

*Mods' note: This is the same fragmentation problem of Android, which Google has been trying to solve with multiple attempts like Android 8's Project Treble and Android 10's Project Mainline. You can read multiple articles debating on this on the web.*

### What has changed in KaiOS 3 over KaiOS 2.5? 

Here's a great summary from u/canyouswim73 (taken from [this post](https://www.reddit.com/r/KaiOS/comments/zgalcg/kaios_31_vs_25/)): 

> v3.x is a generational difference from v2.x. it is a complete rewrite of the OS to support a newer underlying infrastructure. Specifically, v2.x and earlier of the OS are based on Firefox v48, which is *very* old. this is why it is slow (mostly), and why there are other limitations in what the OS can do, specifically when browsing the web. Going to v3.x they have changed the underlaying version of Firefox to v84, which is much more recent and adds many of the new web features we have come to expect (but still no DRM, so no Spotify or similar). 
> 
> so, with that out of the way, there are a few other key differences you'll notice: 
> 
> * v3.x phones have a bit faster processor on them, and the underlaying OS is itself faster, so the overall experience is faster 
> * all apps from the appstore need to be upgraded by their developer to move from v2.x to v3.x compatibility. for this reason the v3 appstore is much less populated (for now) than the v2.x appstore. May of the core apps are there, however, at this point 
> * regarding apps, though - no whatsapp for v3.x yet 
> * the v3.x OS has addressed a handful of common complaints from earlier versions, including the issue with group texting, some improvements to the custom predictive text dictionary, and some other small odds and ends 

If you want to learn more about the update, here are a few bookmarks: 

* [Help Center: Key updates on KaiOS 3.0](https://www.kaiostech.com/help-center/key-updates-on-kaios-3-0/) 
* [Help Center: Apps on KaiOS 3.0](https://www.kaiostech.com/help-center/apps-on-kaios-3-0/) 
* [Developer Portal: KaiOS 3 Overview](https://developer.kaiostech.com/docs/sfp-3.0/introduction/overview) 

## Apps and games

### Is the X app available on KaiOS?

- *Facebook, WhatsApp:* Both are available to download from KaiStore on KaiOS 2.5, and NOT available on KaiOS 3. However, with Facebook, you can use the browser to access the mobile version of the service.
   - **Why are apps like WhatsApp available on v2.5 but not v3?**: v3 isn't made available in India where WhatsApp plays a crucial role in small and medium business, ever since Jio, a major network carrier in the country, dropped KaiOS in favor of Android Go; while JioPhones with v2.5 were more successful and an oppotunity for Facebook/Meta to bring their services to the masses.
   - v3 also features a huge overall redesign, with support for new APIs and hardware interactions, meaning that apps have to be reworked to support the new version. As WhatsApp relies heavily on device APIs, that would create an enormous work for the WhatsApp team to figure out.
   - For KaiOS apps in general, while devices running v3 are sold in the US, it is not available elsewhere for international developers, who made up most parts of KaiStore, to port their apps on. They can only rely on KaiOS's emulators which is missing many of the APIs and functionalities that physical devices have. Physical devices, even then, are essentially locked down by OEMs & developers can only test apps via Submission Portal and hope for the best.
- *Spotify:* NOT available on KaiOS, due to the OS not capable of processing Widevine DRM to decode and play songs from the service. Not to mention term violations and copyright infringements with third-party implementations, on which the company is really strict.
- *Uber:* Mobile web version can be accessed on KaiOS 3, and NOT available on KaiOS 2.5. If you live in the US, the service recently allows you to [call to book](https://reddit.com/r/dumbphones/comments/13kmut0/uber_without_smartphone).
- *Instagram:* Mobile web version can be accessed on KaiOS 3, and NOT available on KaiOS 2.5. Facebook/Meta doesn't open any public APIs to make third-party implementations possible, and restricts such actions via their Terms of Services.
- *Google Duo:* Available to download from KaiStore on selected KaiOS 2.5 devices, such as Nokia 8110 4G and Energizer E241s; others can access by visiting [this address](https://duo.google.com/kaios/welcome) in the browser and select Options > Pin to Apps Menu for quicker access, or sideload from [BananaHackers Store](https://store.bananahackers.net/#gduo).

For other apps, look for them in [KaiStore](https://www.kaiostech.com/store) and [BananaHackers Store](https://store.bananahackers.net). If they're not there, they're not available on KaiOS, either due to ToS violations or developers not being aware of them.

### Can I run Java apps and games on KaiOS?

**NO**, at least not natively. KaiOS, as it's based on web technologies, can only runs apps made in HTML5, CSS and JavaScript, and does not have the APIs to run apps made with Java 2 Micro Edition (J2ME) technologies.

However, same as on Android, you can run them in emulators. There are 2 ways to emulating J2ME apps on KaiOS devices: Luxferre's abandoned [Project KAVA](https://gitlab.com/suborg/project-kava/), and openGiraffes' reworked [Mozilla PluotSorbet](https://github.com/openGiraffes/pluotsorbet-kaios-template). They don't run very well, have many issues and barely work if you're trying to run a graphic-intensive game or an app that heavily relies on real device APIs.

By clicking the links, you'll be taken to their respective GitLab/GitHub repositories where you can find more information and instructions on running them.

### Opening KaiStore stucks at 25%/69%, or results in "Connection error"

- 25%? KaiStore is having a hard time setting up the connections to its servers. Double-check your Internet connection and try again.

- 69%? KaiStore can connect to the servers, but it might have been unable to retrieve the categories and list of apps, most likely due to cache problems. Just like your brain's short-term memory, caches can be misconstrued, so why not give it a fresh new state. Open *Settings*, then under the *Privacy & Security* tab, choose *Browsing privacy*, and *Clear Cache and Saved Data*. Note that this will log you out of some apps.

- 'Connection error'? In most cases, the servers for KaiStore are currently going down at the moment. KaiOS team should be looking into that immediately, and try to get it back up and running in a few hours or so. Have a cup of coffee and enjoy the rest of the day.

## WhatsApp

### Why can't I send and receive files larger than 8MB?

This is to avoid 'out of memory' errors with the nature of WhatsApp's encryption. All things sent through the app's servers – including photos and videos – are encrypted *on device*, and to decrypt them bit-by-bit would take huge chunks of memory, which isn't suitable for KaiOS devices, having hardware as limited as 256MB of RAM.

The only workaround is to ask the other person to send the file through a different service. Since each chat thread in WhatsApp is encrypted with unique keys, it's not possible to forward the file to another person without decrypting and re-encrypting it.

### Can I pair WhatsApp on KaiOS with WhatsApp Web?

Unlike the Android and iOS version, as of right now, the KaiOS version of WhatsApp is **NOT** capable of pairing your account with the web interface. We're currently unaware of any hardware limitations that prevent this feature to be used on this version.

On a related note, you cannot pair with WhatsApp Web on another device before logging in WhatsApp on KaiOS. It'll force logging out the web interface.

### Does my phone support WhatsApp voice calls?

**Depends on KaiOS version.** If you have these, you're good to go:

- KaiOS 2.5.1.2 and newer, KaiOS 2.5.2.2 and newer, KaiOS 2.5.3.1 and newer, KaiOS 2.5.4 and newer;
- WhatsApp version 2.2110.41 and newer.

As all calls within the service are end-to-end encrypted, in addition to the need of specific WhatsApp versions, the feature also requires a hardware encrypting security module called SELinux, and some new system files, both can only be found on certain versions of KaiOS.

Note that the 512MB RAM requirement given by KaiOS team is not true. Kudos to BananaHackers team for their research of WhatsApp on KaiOS's source code!

OEMs should be working on an update for your phone to support WhatsApp voice calls. To check for software updates, head over to *Settings*, under the *Device* tab choose *Device information*, then *Software updates*.

I've written [a detailed post on this](https://www.reddit.com/r/KaiOS/comments/ptsvue/whatsapp_voips_real_system_requirements_based_on/) if you want to dive deeper on this and know what this security module will also affect you.

# Devices

[See Quick reference table on Devices/BananaHackers Wiki.](https://wiki.bananahackers.net/en/devices)

# Developer resources

- [Official documentation portal](https://developer.kaiostech.com)
- KaiOS Technologies' [List of recommended resources for developing KaiOS apps](https://www.kaiostech.com/learn-to-develop-for-the-kaios-operating-system-with-these-resources)
- [YOUR FIRST APP, a little tutorial on how a KaiOS application works](https://sites.google.com/view/bananahackers/development/your-first-app) on BananaHackers website
- farooqkz's [A not so brief introduction to KaiOS and app development for it](https://blog.bananahackers.net/farooqkz/a-not-so-brief-introduction-to-kaios-and-app-development-for-it) on BananaHackers Blog
- [KaiOS Game Development Tutorials – Complete Guide](https://gamedevacademy.org/kaios-game-development-tutorials)
- u/tbrrss's [KaiOS development blog](https://kaios.dev)
- Huzaifa Arif's [KaiOS: Everything you need to know!](https://medium.com/proximity-labs/kaios-everything-you-need-to-know-383bd0c3d081) on Proximity Labs/Medium
- Nolan Lawson's [The joy and challenge of developing for KaiOS](https://nolanlawson.com/2019/09/22/the-joy-and-challenge-of-developing-for-kaios)
- [List of B2G device APIs](https://contest-server.cs.uchicago.edu/ref/JavaScript/developer.mozilla.org/en-US/docs/Archive/B2G_OS/API.html)
- [Can I Use utility](https://caniuse.com) to check API compatibility with v2.5 (Gecko 48.0a1) or v3 (Gecko 84)
- [KaiAds SDK implementing instructions](https://www.kaiads.com/publishers/sdk.html)
- [Martin Kaptein's guide to sideloading apps on KaiOS](https://kaptein.me/blog/sideloading-and-deploying-apps-to-kai-os/) ([video by KaiOS Technologies](https://www.youtube.com/watch?v=wI-HW2cLrew))
- Into hacking the phones? Check out [BananaHackers website](https://bananahackers.net) and [BananaHackers Wiki](https://wiki.bananahackers.net)