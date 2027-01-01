<p align="center">
  <a href="README.md"><img alt="English" src="https://img.shields.io/badge/English-%E2%9C%93%20current-2f81f7?style=for-the-badge"></a>
  <a href="README.zh-CN.md"><img alt="中文" src="https://img.shields.io/badge/%E4%B8%AD%E6%96%87-6b7280?style=for-the-badge"></a>
</p>

# HamerDesk

**No root required. Turn any Android phone or tablet into a computer with one tap — plug the device into a monitor and it becomes a small Android desktop.**

HamerDesk is an independently built Android launcher / desktop system: on a phone in portrait it is an ordinary home screen; once you connect an external display or enter desktop mode, it turns into a desktop environment with a status bar, application windows and a floating dock. The companion receiver app **HamerLink** can cast that desktop over the network to another device or a TV.

- Platform: Android 10 and above (API 29+)
- Author: independent developer (xiongxiaobai16)
- License: **free to use, source code not public** — see [LICENSE](LICENSE)

> This repository only holds **installation packages, documentation and assets**; the source is maintained in a private repository. So this is not an "open-source project" — it is "free software". Those two are not the same thing, please don't mix them up.

---

## Screenshots

| Phone home screen | One Step · multi-window |
| :---: | :---: |
| <img src="screenshots/phone.jpg" width="270"> | <img src="screenshots/onestep.jpg" width="270"> |

| Landscape / tablet home screen | Desktop mode on an external monitor |
| :---: | :---: |
| <img src="screenshots/tablet.jpg" width="620"> | <img src="screenshots/desk.jpg" width="620"> |

---

## What it solves

Most "turn your phone into a desktop" solutions either work only inside the vendor's own ecosystem, or they simply blow up the phone screen — with the wrong resolution, the wrong aspect ratio and the wrong keyboard. HamerDesk does it differently:

1. **Plug in a monitor and desktop mode starts by itself.** The external display shows a real desktop picture (status bar + application windows + dock), while the phone's own screen stays a phone home screen. The two sides do not interfere with each other.
2. **Apps open in windows.** Every app runs on its own virtual display, so a window can be dragged, resized, maximized and shrunk back to a small window — not just a stretched phone screen.
3. **The keyboard follows the display.** On the phone you use the system input method; connecting a monitor switches to the HamerDesk keyboard automatically, and unplugging switches back.
4. **One dock, two forms.** A centred icon capsule on the phone, and a floating transparent dock at the bottom of the desktop. The style is switchable.

---

## Main features

**Phone home screen**
- 4-column icon grid, multiple pages; icons can be dragged, moved across pages and grouped into folders
- Icon style and shape are switchable (including hand-drawn gradient 3D icons)
- Widgets: clock, weather, notes and more, pinned to the right-hand column
- Leftmost page: time and weather, a search row and a two-column widget grid
- Dock: flash-capsule trigger, search bar, battery capsule, recent tasks, Wi-Fi capsule

**Desktop mode (external monitor / tablet landscape)**
- Status bar on top and a floating transparent dock at the bottom (frosted glass, colour matched with Control Center)
- Apps run as windows: drag, resize, maximize, minimize, side-by-side multi-window
- One Step multitasking: slot column on the left, main area on the right; switching between apps never restarts them
- Mouse, keyboard and touchpad gestures (two-finger scrolling, multi-finger switching) go straight into real windows

**Three global dock styles**
- Default (transparent phone dock + floating transparent desktop dock)
- Classic Smartisan (frosted phone dock + frosted desktop dock)
- Apple-like (a pill dock on the phone that hugs the icons instead of spanning the whole screen)

**Input and voice**
- HamerDesk keyboard + virtual keyboard, enabled automatically when a monitor is connected and switched back on disconnect
- Offline speech recognition: the model is not bundled into the APK and is imported from a local package; recognition never goes online

**Other**
- Big Bang style word picking (implemented with accessibility; works directly on HamerDesk's own pages)
- Bring up the One Step sidebar in any app: a draggable floating ring (34dp by default, centred on the status bar, fully transparent)
- Global settings backup: desktop layout, icons, wallpaper and every toggle saved into one JSON, with automatic backups (the 5 most recent are kept)
- Screen casting: HamerLink receiver — the sender discovers receivers on the local network automatically and starts with one tap; the receiver needs no interaction at all
- Shizuku privilege channel without root, for features that need shell-level access

---

## Installation

1. Download the latest `HamerDesk-x.y.z-formal.apk` from [Releases](../../releases).
2. Allow "install unknown apps" on the phone, then grant the permissions it asks for (storage, accessibility, notifications).
3. For shell-level features (switching input methods, writing to public folders, some window operations) install [Shizuku](https://shizuku.rikka.app/) and authorize it. HamerDesk still works without it — only those features are unavailable.
4. External monitor: use a USB-C to HDMI/DP cable or a Type-C hub; desktop mode starts as soon as it is plugged in.

**Verification**: the APK is signed with a fixed key, certificate SHA-256 fingerprint

```
8347202fc6e2ae90732c3814a1a17b208c0a3fad30fd5d48826af38cb1472aa6
```

Every release lists the SHA-256 of its APK, so you can check it before installing.

### Compatibility

- Minimum Android 10 (API 29); the target version follows the latest SDK
- Tested on OPPO Find X8 (PKB110/PKJ110, Android 16/17) and on a Nut TNT go (Android 9, as the receiver)
- Vendors differ in what they restrict around `VirtualDisplay`, multiple displays and background launches; if you run into trouble, please open an [Issue](../../issues)

---

## HamerLink (casting receiver)

A separate receiver app (package name `com.chuizios.streamsink`), shipped as its own APK, that can be installed on an old phone, tablet or TV box:

- Download: in [Releases](../../releases) look for the entry tagged **`hamerlink-v0.4.4`** and take `HamerLink-x.y.z.apk`;
  the receiver has its own version numbers and is released independently of the desktop app's `v0.42.0`-style releases, so the two are never mixed up
- Signed with the same official key as the main app (identical fingerprint, so it is trusted directly)
- Minimum **Android 4.1** (API 16): contains no `.so` files, one APK for both 32-bit and 64-bit, so it installs even on old TV boxes and old tablets
- Opens straight into a waiting screen and requires no operation
- The sender (the phone running HamerDesk) discovers receivers on the local network automatically; one tap starts casting
- Supports 1080p / 60 fps; the picture is scaled to the receiver's real screen, with no stretching and no black bars
- Audio comes out of the receiver by default and the phone can be muted; both ends can adjust the volume
- Verified on a real **Android 4.3 (API 18)** device: picture and touch forwarding both work. For such old hardware use
  `1280×720 / 30 fps / 4 Mbps` (clear and responsive on 2.4 GHz Wi-Fi); pushing it to 1600×992@60 / 12 Mbps feels noticeably laggy,
  because those old systems have no low-latency decoder and 2.4 GHz packet loss turns into delay

---

## FAQ

**Q: Is this open-source software?**
No. HamerDesk is free to use, but the source is not public; this repository only holds the APK and the documentation. The interface and interactions take cues from the publicly visible behaviour of some products, listed item by item in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

**Q: Why does it need Shizuku?**
Switching input methods, writing to public storage and operating windows across apps are things ordinary app permissions cannot do, and we did not want to ask users to root their devices. Shizuku borrows a shell identity through ADB or wireless debugging and can be stopped at any time.

**Q: Does speech recognition need a network connection?**
No. The speech model runs locally, and since it is large it is not packed into the APK — you import it as an extra package. Recognition never leaves the device.

**Q: Nothing happens when I connect a monitor.**
First check that the display is recognised (you should see the external screen in system settings), then check that HamerDesk has the "display over other apps" permission. Some models also need "force desktop mode" enabled in developer options.

**Q: Will it replace my phone's own home screen?**
Only if you set HamerDesk as the default launcher will it take over the Home key; you can also open it from its icon without doing that. To go back, change the default launcher back in system settings.

---

## Feedback

- When filing an Issue, please include: device model, Android version, HamerDesk version, steps to reproduce, screenshots or a screen recording
- Crash logs: Settings → About → Crash logs (also available under `/sdcard/HamerDesk/crash/`)

---

## Relationship to other products

HamerDesk has no relationship with Smartisan Technology (Smartisan OS / TNT), Samsung (Samsung DeX) or their affiliates, is not authorized by them and does not represent their positions. This project contains none of their icons, fonts, wallpapers, sound effects or any other assets.

The interface and interactions take inspiration from the **already publicly visible** behaviour of Smartisan OS / TNT, Samsung DeX, Super Launcher, NeoDesktop, AndroMeld, OpalDesk (MIT) and scrcpy (Apache-2.0); what was studied is form and flow — all code and assets are written by ourselves. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for the full statement.

---

## License

Free to use; source not public; the name "HamerDesk" and the project icon are not licensed together with the APK. See [LICENSE](LICENSE) for details.
