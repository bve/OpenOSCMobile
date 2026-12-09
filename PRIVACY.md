# OpenOSC Mobile Privacy Policy

**Last updated: 2026-12-09**

This Privacy Policy describes how the OpenOSC Mobile app for iPhone and iPad ("the app") handles data.

## Who we are

The OpenOSC Mobile project ([bve](https://github.com/bve)) maintains the app. For privacy questions, email [stretch_dorsal.94@icloud.com](mailto:stretch_dorsal.94@icloud.com).

## Summary

The app connects directly to the measurement instrument you select. It has no user accounts, advertising, analytics, tracking or developer server. The developer does not collect data through the app. You can separately choose to contact support by email or through GitHub.

## Data processed on your device

To control your instrument, the app connects directly to the instrument you choose and processes on your device: measurements, waveforms, multimeter readings, screenshots and files read from the instrument, the instrument's model, firmware version and serial number, and the network address you connect to. This data is not sent to us or to any third party.

System services used by the app, such as the App Store, are provided by Apple under [Apple's Privacy Policy](https://www.apple.com/legal/privacy/).

## Files you open (imports)

When you import a file, the app reads it on your device:

- Scope reference waveforms and arbitrary-generator tables are read into memory and are not kept after the app closes.
- Multimeter logs you import are copied into the app's own storage so you can open them again.

## Data the app stores on your device

- **Recent devices:** the address, model and firmware version of instruments you connected to. Touch and hold an entry on the connection screen and choose Forget to remove it.
- **Settings:** display and measurement preferences, such as channel colours and labels, saved scope setups and appearance.
- **Files created after your action:** exports (CSV, PNG, PulseView .sr), waveform recordings and multimeter logs you start, files you download from the instrument, and imported multimeter logs. They are saved in the app's Documents folder, which you can see in the Files app under the app's name. Images prepared for sharing may be written to the app's temporary storage.
- **Diagnostics:** only when you tap the diagnostics export, the app writes a text report on your device. The instrument's serial number and address are included only if you switch that option on. The report is shared only if you choose to share it.

### How long it is kept

This data stays on your device until you delete it (files in the Files app or in the app, recent devices with Forget) or until you delete the app, which removes its data from the device. The app itself makes no backups and uploads nothing. Backups of your iPhone or iPad, made in iCloud or on a computer according to your Apple device and backup settings, may include the app's local files; we do not receive them.

## Sharing

The app shares a file only when you choose to share it with the iOS share sheet. Where that file goes is your decision and is subject to the destination's own terms.

## Permissions

- **Local Network:** requested when you connect to an instrument over Wi-Fi; used to find and reach it.
- **Bluetooth:** requested only if you use the Bluetooth connection option.

You can change both in iOS Settings at any time. Demo mode works without them.

## Demo mode

Demo mode uses simulated data generated on your device. It needs no account, no network and no instrument.

## Support purchases

Every feature of the app is free. On iOS/iPadOS 18 or later, four optional support purchases (Buy me a coffee, Support OpenOSC, Gold Supporter, Platinum Supporter) let you support development; they can be bought again and unlock nothing. The app shows symbolic badges with how often each level was bought, worked out on your device from the signed transaction history that Apple's StoreKit provides; nothing is sent to us. On iOS/iPadOS 17 no new support purchases are offered.

Purchases, refunds and Ask to Buy are processed by Apple. We do not receive your payment details or your Apple Account information.

## Support by email

When you email us, we receive your email address and the information you choose to include. We use it to answer and resolve your request. We keep correspondence as needed to handle your request and meet applicable legal obligations.

## Support requests on GitHub

Support requests are voluntary and separate from the app: the app never sends anything to GitHub.

- The support form creates an **issue in a public GitHub repository**. Anyone can read it, together with your GitHub username and profile link, and it may be indexed by search engines.
- Submitting requires a GitHub account. GitHub processes your account and the content you post under the [GitHub General Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).
- Please share only the minimum needed: the app version and anonymised steps. Do not post your email address, name, postal address, IP addresses, instrument serial numbers, purchase or Apple Account details, measurements, files, screenshots with personal information or raw logs.
- We use what you post only to answer your request and to improve the app. If you posted something by mistake, you can edit your issue and edit or delete your comments on GitHub; you can also ask in a new request, without repeating the data, for an issue to be removed.

## Changes

We will publish any changes to this policy in this file with a new date. The history of changes is visible in this repository.

## Contact

Email [stretch_dorsal.94@icloud.com](mailto:stretch_dorsal.94@icloud.com) for support or privacy questions. You can also use the [GitHub support form](https://github.com/bve/OpenOSCMobile/issues/new?template=support.yml) for a public request.
