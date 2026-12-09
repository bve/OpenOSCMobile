# OpenOSC Mobile Support

Help for **OpenOSC Mobile** on iPhone and iPad (iOS/iPadOS 17 or later).

Use this page for setup and troubleshooting, or read the [Privacy Policy](PRIVACY.md).

## Ask for help

For direct support or a privacy question, email [stretch_dorsal.94@icloud.com](mailto:stretch_dorsal.94@icloud.com).

For a public question or bug report, [open a GitHub support request](https://github.com/bve/OpenOSCMobile/issues/new?template=support.yml).

- The form creates a GitHub issue. **Issues are public**: anyone can read them.
- You need a GitHub account to submit the form.
- Share only the minimum: app version and anonymised steps. **Do not include** your email address, name, IP addresses, instrument serial numbers, purchase or Apple Account details, measurements, files, screenshots with personal information or raw logs.
- The [Privacy Policy](PRIVACY.md) describes what happens when you contact us.

## Try the app without hardware

Open the app and tap **Try demo mode** on the connection screen. Demo mode shows every screen with a simulated instrument. Its data is synthetic and labelled **SIMULATED**, and it does not demonstrate compatibility with any hardware. No account, network or instrument is needed.

## Using a real instrument

Live measurements need a handheld instrument running OpenOSC firmware with the OpenOSC Wireless Module, on the same local Wi-Fi network as your iPhone or iPad. Live use has been checked with a ZT703S over local Wi-Fi. Available functions depend on your instrument and its firmware.

## Troubleshooting

**The app cannot connect**
- Enable Wi-Fi SCPI on the instrument (Settings → Wireless Module).
- Your own Wi-Fi: join the instrument to your 2.4 GHz network on the instrument, then connect in the app to `openosc.local` or the IPv4 address shown on the instrument.
- No router: switch the Wireless Module to access-point mode, join its network (`OpenOSC-…`) in iOS Settings → Wi-Fi, stay connected even if iOS says there is no Internet, then connect to `openosc.local` or `192.168.4.1`.
- Allow Local Network access when iOS asks. If you declined it, enable it in Settings → Privacy & Security → Local Network.

**The instrument screenshot does not work**
- Use the TCP connection (port 5025). Over WebSocket, instrument screenshots are currently not available because of a firmware limitation.

**Readings lag or stop**
- Wireless readings can lag or stop on weak links; move closer or use a less busy network. Do not use the app as a safety check.

**Security**
- SCPI over Wi-Fi is not encrypted. Use it only on a network you trust, and never expose the instrument to the Internet.

## Support Development

Every feature of the app is free. In the app, About → Support offers four optional support purchases (Buy me a coffee, Support OpenOSC, Gold Supporter, Platinum Supporter). They unlock nothing and can be bought again. Each level you bought appears as a symbolic badge with a count, worked out on your device from your App Store purchase history. Prices are shown in the App Store.

- Support purchases require iOS/iPadOS 18 or later. On iOS/iPadOS 17 every app feature works the same; only support purchases are not offered.
- **Restore purchases** on the same page re-syncs with the App Store and refreshes the badges.
- Payments, refunds and Ask to Buy are handled by Apple. For billing questions, contact Apple Support; do not post purchase details in an issue.

## What to include in a request

- The app version (About in the app: from the connection screen, or Device → About).
- Optionally: iOS/iPadOS version, device model (e.g. "iPhone 15"), instrument model and firmware version, connection type.
- What you did, step by step, and what happened, without personal or measurement data.
