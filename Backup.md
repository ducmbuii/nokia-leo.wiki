[Murphy's Law] reads, "Anything that can go wrong, will go wrong". It's a proverb from the late 1940s, and while it may not be as academically accurate and influential as [Newton's laws of motion], it's generally acknowledged as a rule of thumb across experimental subjects such as social relations, business, research and technology. Even when you push your luck, things can unexpectedly go south, so it's always good to prepare for the worst.

Here's the thing: Despite going through technological advancements in the last 50 years, when it comes to modification, electronic devices still remain prone to human errors. Detailed documentation does not shield you from incorrectly following any instructions, which would render the device in question unbootable or worse.  Hence [backups] exist as a fallback to help prevent data loss or even return to the previous state in case *it* does happen.

While performing a system backup isn't possible on the 6300 4G, settings can be found for backing up each app:
- Contacts: 
  - Built-in Contacts app offers options to export your contacts to a CSV file on your SD card, send through Bluetooth to other devices or upload to Web services such as Google Contacts and Outlook. To do so, go to Contacts, Options, Settings, Export contacts, choose the destination and contacts.
  - Third-party solutions are also available, such as [PhoneCopy in KaiStore] or D3SXX's [kaios-backup]
- Messages: On debug-enabled devices, you can sideload `certified` apps such as D3SXX's [kaios-backup] or Fiachra1993's [kaios-sms-backup] which uses Firefox OS APIs to export your SMS and MMS text messages to JSON or CSV files.
- Events:
  - Built-in Calendar app allows syncing events through Google, ActiveSync or CalDAV accounts. If you only have a small number of events, you can migrate each of those to your online calendars.
  - strukturart's [greg] allows syncing events with Nextcloud as well.
- Notes: Each entry can be shared over texts, Bluetooth or email.

[Murphy's Law]: https://en.wikipedia.org/wiki/Murphy%27s_law
[Newton's laws of motion]: https://www.britannica.com/science/Newtons-laws-of-motion
[backups]: https://simple.wikipedia.org/wiki/Backup
[PhoneCopy in KaiStore]: https://www.kaiostech.com/store/apps/?bundle_id=com.phonecopy.phonecopy
[kaios-backup]: https://github.com/D3SXX/kaios-backup
[kaios-sms-backup]: https://github.com/Fiachra1993/kaios-sms-backup
[greg]: https://github.com/strukturart/greg