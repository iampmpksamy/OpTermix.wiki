# Android app

The app shows the spaces, agents and machines of **your own Hub** on a phone or tablet. You can watch a terminal live, take control and type, and get a notification when a coding agent waits for you. It talks to your Hub and to nothing else.

## What you need

- Android 10 or later, on a 64-bit or 32-bit ARM device.
- A [Hub](Self-hosted-Hub) that the device reaches over **https**: 0.10.0 or later, 0.11.0 for the QR code.
- Phones allowed on the Hub. They are off until you turn them on in two places:
  1. Start the Hub with `OPTERMIX_HUB_MOBILE=1` (in `.env`, or in the CasaOS app's settings).
  2. In the web app: **Settings → Server connection → Allow phones and tablets**.

## Install

Download `OpTermix-<version>.apk` from the [latest release](https://github.com/iampmpksamy/OpTermix/releases/latest) on the device and open it. Android asks once whether the browser or Files may install apps. Its checksum is in `SHA256SUMS-android.txt`. The app is not on Google Play yet.

## Pair the device

1. In the Hub's web app open **Pair a device** and open a pairing window.
2. In the app tap **Scan the QR code on the Hub**, or type the Hub's address and the code. Give the device a name and press **Pair this device**.
3. Both screens show a **fingerprint** of 16 characters. Compare them.
4. In the web app confirm that they match and press **Approve device**.

A scanned code also names your Hub's key, so a false address gets nothing. A typed code cannot do that: check the address you type.

## Good to know

- **Lost device:** in the web app, **Settings → My devices → Revoke**. It is cut off at once.
- **Not needed any more:** in the app, **Settings → Forget this Hub**.
- A device that is not used for 90 days has to be paired again.
- Notifications are off until you turn them on in the app. On a locked screen they say only "An agent needs you".
- On Android 10 to 12 screenshots of the app are blocked. That is the only way there to keep terminals out of the recent-apps list.

## What it does not do yet

No Approve/Deny buttons (you answer an agent in its terminal), no new tabs or splits, no files, no Git, no copy or paste in a terminal, and one Hub at a time.

Full guide: [ANDROID-APP.md](https://github.com/iampmpksamy/OpTermix/blob/main/docs/ANDROID-APP.md)
