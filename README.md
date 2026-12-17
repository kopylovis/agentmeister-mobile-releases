<p align="center">
  <img src="icon.png" width="112" alt="Agentmeister">
</p>

<h1 align="center">Agentmeister for Android and iPhone</h1>

<p align="center">English · <a href="README.ru.md">Русский</a></p>

The phone app for [Agentmeister](https://github.com/kopylovis/agentmeister), the macOS app for Claude Code, Codex and
Antigravity. It shows the tabs of your Mac and lets you answer permission requests and questions, send prompts and
files, start sessions and read diffs. Only the Mac talks to the AI services, the phone never does.

| | Android | iPhone |
| --- | --- | --- |
| Install | [Download agentmeister.apk](https://github.com/kopylovis/agentmeister-mobile-releases/releases/latest/download/agentmeister.apk) | [Join on TestFlight](https://testflight.apple.com/join/vsGDyrRV) |
| Needs | Android 13 or newer | iOS 26 or newer |
| Updates | In the app, you confirm each one | Through TestFlight |
| What's new | [Releases](https://github.com/kopylovis/agentmeister-mobile-releases/releases) | In TestFlight |

This repository holds the signed Android builds. Apple doesn't allow installing an iPhone beta from a file, so there is
no iOS build here, only the TestFlight link.

## Android

1. Download [agentmeister.apk](https://github.com/kopylovis/agentmeister-mobile-releases/releases/latest/download/agentmeister.apk)
   on the phone and open it.
2. Android asks to allow installs from your browser or file manager. Allow it and confirm.

After that the app looks for a newer build when you unlock it and shows a banner. You can also check in Settings ›
Application › Check for updates. The app checks the size, SHA-256, version and signing certificate of the download
before it opens the installer.

<table>
  <tr>
    <td width="25%"><img src="screenshots/android-tabs-dark.png#gh-dark-mode-only" alt="Tabs of the Mac on Android"><img src="screenshots/android-tabs-light.png#gh-light-mode-only" alt="Tabs of the Mac on Android"></td>
    <td width="25%"><img src="screenshots/android-approval-dark.png#gh-dark-mode-only" alt="A permission request on Android"><img src="screenshots/android-approval-light.png#gh-light-mode-only" alt="A permission request on Android"></td>
    <td width="25%"><img src="screenshots/android-choice-dark.png#gh-dark-mode-only" alt="Claude's question with options on Android"><img src="screenshots/android-choice-light.png#gh-light-mode-only" alt="Claude's question with options on Android"></td>
    <td width="25%"><img src="screenshots/android-browser-dark.png#gh-dark-mode-only" alt="Browser through the Mac's proxy on Android"><img src="screenshots/android-browser-light.png#gh-light-mode-only" alt="Browser through the Mac's proxy on Android"></td>
  </tr>
</table>

## iPhone

1. Install [TestFlight](https://apps.apple.com/app/testflight/id899247664) from the App Store.
2. Open [the invitation](https://testflight.apple.com/join/vsGDyrRV) on the iPhone and press Install. The beta has a
   limited number of places, so the link can say it's full.

TestFlight installs new builds and shows what changed. A beta build works for 90 days, a newer one starts the count
again.

<table>
  <tr>
    <td width="25%"><img src="screenshots/iphone-tabs-dark.png#gh-dark-mode-only" alt="Tabs of the Mac on an iPhone"><img src="screenshots/iphone-tabs-light.png#gh-light-mode-only" alt="Tabs of the Mac on an iPhone"></td>
    <td width="25%"><img src="screenshots/iphone-approval-dark.png#gh-dark-mode-only" alt="A permission request on an iPhone"><img src="screenshots/iphone-approval-light.png#gh-light-mode-only" alt="A permission request on an iPhone"></td>
    <td width="25%"><img src="screenshots/iphone-choice-dark.png#gh-dark-mode-only" alt="Claude's question with options on an iPhone"><img src="screenshots/iphone-choice-light.png#gh-light-mode-only" alt="Claude's question with options on an iPhone"></td>
    <td width="25%"><img src="screenshots/iphone-browser-dark.png#gh-dark-mode-only" alt="Browser through the Mac's proxy on an iPhone"><img src="screenshots/iphone-browser-light.png#gh-light-mode-only" alt="Browser through the Mac's proxy on an iPhone"></td>
  </tr>
</table>

## Connecting to the Mac

You need [Agentmeister on the Mac](https://github.com/kopylovis/agentmeister#install) and a relay where the two meet. The
shared relay needs a key, [ask for one here](https://remote.monoroh.com/access/), or run
[your own](https://github.com/kopylovis/agentmeister/blob/main/remote/relay/README.md).

1. On the Mac, open Settings › Remote access and turn access on.
2. Press Connect and choose Phone by QR code. The code works for 2 minutes.
3. Scan it in the app, then type the six digits from the phone on the Mac.

The relay can't read messages between the phone and the Mac. The app locks with your fingerprint, Face ID or PIN.
[More about the phone app](https://github.com/kopylovis/agentmeister/blob/main/docs/remote.md).

## Checking the APK yourself

`app-release.json` in each release has the version, size and SHA-256 of the APK.

```bash
shasum -a 256 agentmeister.apk
apksigner verify --print-certs agentmeister.apk
```

The SHA-256 of the signing certificate is always the same:

```
7a93975fdccc972a6af73d8520bcd5dd0bcdcce3e9872c1845a563901829ebc6
```

## Problems and ideas

Write in [issues](https://github.com/kopylovis/agentmeister-mobile-releases/issues) and say which phone, system version and app build you have. Remove keys,
pairing codes and private text from screenshots first.

The screenshots show made-up projects from the app's demo mode.
