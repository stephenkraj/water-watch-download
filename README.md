# 💧 Water Watch

An Android app that reads your Aegir smart water meter and sounds an alarm when a tap seems to have been left open.

### [⬇ Download for Android](https://github.com/stephenkraj/water-watch-download/releases/latest/download/Water-Watch.apk)

![Total downloads](https://img.shields.io/github/downloads/stephenkraj/water-watch-download/total?label=downloads&color=1F6FE0) ![Latest version](https://img.shields.io/github/v/release/stephenkraj/water-watch-download?label=version&color=1F6FE0)

**[What's new](CHANGELOG.md)** · If you have version 0.1.21, please [update](#update): its alarm can be missed while the phone is asleep.

## What it does

- Alarm for a possible open tap, for water running at night, or for any use while you are away
- This month's litres, cost and expected bill, with a monthly budget
- Daily and hourly charts, and a two-week pattern view
- Weekly summary
- Alert details with an hourly chart, and a ready-made email ticket for Aegir
- Download your data as Excel, CSV or PDF

![Screens with sample data](screens.png)

## Install

**80-second install video, with voice guidance:** [tap to download it (3 MB)](https://github.com/stephenkraj/water-watch-download/raw/main/install-video.mp4), then open it on your phone.

[<img src="install-video.png" width="360" alt="Download the install video">](https://github.com/stephenkraj/water-watch-download/raw/main/install-video.mp4)

Or follow these steps:

1. You need an Android phone (version 8 or newer) and a flat with an Aegir meter that you can already see on [aegir.app](https://aegir.app). It does not work on iPhone.
2. Tap **Download for Android** above and open the file. If Android asks, allow your browser to install apps.
3. Sign in with the mobile number registered with Aegir. You get a code by SMS.
4. Allow notifications and background checks, then use **Settings > Ring in 1 minute** and lock your phone to test the alarm.
5. On Samsung phones, set the app's battery to **Unrestricted**. Don't use **Force stop**: it turns the alarms off until you open the app again.

## Update

Don't uninstall the old version. If you do, you lose your settings and have to sign in again.

1. Tap **Download for Android** at the top of this page and open the file.
2. Tap **Update**. If Android asks, allow your browser to install apps, then go back.
3. Open the app once.
4. Scroll to the bottom of **Settings** and check that it shows the newest version number.
5. Use **Settings > Ring in 1 minute** and lock your phone to test the alarm.

## Found a problem?

In the app, open **Settings > Share log** and send the log to Stephen, or tap the email address at the bottom of **Settings**. Please say:

- what happened, what you expected, and at what time
- your phone model
- the version number at the bottom of **Settings**

The log shows when the app checked and how much water was used, so send it privately, not in a group or on this page. Ideas are welcome too.

## Please know

- **Alarms are not instant.** The app checks every 15 minutes and depends on when Aegir's readings arrive, so an open-tap alarm can take 45 minutes to two hours. Do not rely on it as your only protection against flooding.
- **Your data stays on your phone.** The app talks only to aegir.app. A ticket is sent only if you press Send in your own email app. It has no ads and no tracking.
- **This is a personal project.** It is not made, checked or supported by Aegir or i47 Labs, and it can stop working if their website changes.

Built by Stephen Kanakaraj
