<p align="center"><img src="assets/icon-512.png" width="128" alt="G8 Control icon"></p>

# G8 Control

**English** · [Español](README.es.md)

A lightweight, **unofficial** Android app to configure the **GameSir G8+ (G8 Galileo+)** controller from an Android tablet over **Bluetooth LE**. It is an alternative to GameSir’s official app that only does controller configuration: no accounts, no ads, no analytics and **no internet access at all** (the app does not even request the internet permission). The app is in **English, Spanish and Simplified Chinese (简体中文)**, following the system language.

This repository contains the **compiled app** (*Releases* section). The source code is not published for now.

> ⚠️ Unofficial project, not related to GameSir. Use it at your own risk. Read the **[legal notice](DISCLAIMER.md)** before installing it.

## Download

| Version | File | SHA‑256 |
|---|---|---|
| **0.1.0** | `G8Control-0.1.0.apk` (in *Releases*) | `6e18b53d3a98d0f22c82ecabfd93c465cc7ac04ebdde61228363934cd2ca28a1` |

Check the file before installing it: `sha256sum G8Control-0.1.0.apk`. What changed in each version: [changelog](CHANGELOG.md).

**Requirements:** Android 12 or later with Bluetooth LE, and a GameSir G8+ **paired with the tablet in Android mode** (it shows up as `GameSir-G8+`). No root, Shizuku or account needed. Tested on a Lenovo Legion Y700 Gen5 (TB323FU) with controller firmware 2.12 (GCM protocol 1.0).

## What it can configure

| Area | Features |
|---|---|
| Controller | Information (firmware, hardware, Bluetooth version, manufacturing date, GCM version) and both batteries |
| Sticks | Inner and outer dead zones of each stick; D‑pad diagonal lock, left stick ↔ D‑pad, original mode of each stick |
| Triggers | Start and end dead zones of each trigger; Hair Trigger |
| Buttons | ABXY layout; remap of the L4 and R4 back paddles; macros recorded on the controller are shown and can be removed |
| Vibration | Grip motor levels; a 1‑to‑5‑second test and a live test by pressing LT or RT |
| Backups | JSON backup of every setting read; “Factory values” per section; “Restore backup” to a reference saved before G8 Control changed anything |
| Test | Full‑screen live view of sticks (with their dead zones), triggers, buttons and D‑pad, as Android receives them; hold Home for 2 s to leave |
| Help | The controller’s own button combinations (power, modes, turbo, M, reset), drawn and animated, and a guide to the app |
| Tablet (optional) | Use the tablet with the controller attached: View + a button opens notifications, quick settings, recents, home, back or Circle to Search, and an on‑screen handle offers the same actions |

Every change is written to the controller, acknowledged and **read back to verify it**. The settings are stored in the controller itself and apply in all its modes; G8 Control only changes them while the controller is in Android mode, the only mode where every change has been verified.

**What it does not do:** firmware updates, G‑Touch mode, switching the connection mode, trigger vibration (the G8+ has no trigger motors), other controllers.

## Using it

1. Pair the controller in Android’s Bluetooth settings with the controller in **Android mode**.
2. Open G8 Control and grant the **Nearby devices** permission. The app does not scan for devices or use your location: it only talks to the paired `GameSir-G8+`.
3. G8 Control connects by itself and reads every setting. It saves a backup before allowing any change.
4. If GameSir’s app is open, stop it first (Settings → Apps → GameSir → Force stop): both apps would receive the controller’s replies.

### Using the tablet with the controller attached (optional)

In full‑screen apps the controller’s frame makes it hard to swipe from the edge. G8 Control includes an **optional accessibility service** for that:

| Hold View and press | Action |
|---|---|
| Y | Notifications |
| X | Quick settings |
| LB | Recents |
| A | Home |
| B | Back |
| RB | Show or hide the on‑screen handle |
| R3 | Circle to Search (with gesture navigation) |

- **Turning it on:** Controller → “Using the tablet with the controller attached” → “Enable in Accessibility”. As the app does not come from a store, Android may first ask you to “Allow restricted settings” in the app info (⋮).
- **Modes:** it works in Android mode and with the dongle. In DS4, Pro Controller and Xbox modes too, while the G8+’s Bluetooth LE link is connected; if you use another controller of those kinds at the same time, turn that option off in the card.
- View always reaches the game: only the second button is held back.
- **Privacy:** the service only reads the G8+’s buttons. It does not read the screen or other apps’ content, stores nothing and does not use the internet. If you don’t turn it on, it does nothing.

Backups and the traffic log are kept in the app’s storage on your device (`Android/data/dev.g8control/files/`). They do not include the controller’s Bluetooth address or chip ID.

## License

- **Documentation:** [CC BY‑SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/): you can share and adapt it, even commercially, crediting the source and keeping the same license.
- **App (APK):** free to use and to redistribute unmodified; no modified versions or sale.

Details: [LICENSE](LICENSE.md).

## Notice

GameSir is a trademark of Guangzhou Xiaoji Technology. Lenovo and Legion are trademarks of Lenovo. They are mentioned only to identify the compatible hardware. See the full [legal notice](DISCLAIMER.md).
