# PixPad — 362 KB Serverless Bluetooth HID Trackpad, Air Mouse & Macro Deck

[![Android 9+](https://img.shields.io/badge/Android-9%2B%20(API%2028--36)-1F6FE0?style=flat-square)](https://11pixels.vn/en/pixpad/)
[![Play Store Size](https://img.shields.io/badge/Play%20Store%20Size-362%20KB-FFC83D?style=flat-square&labelColor=1B2440)](https://11pixels.vn/en/beta/)
[![Zero Ads](https://img.shields.io/badge/Ads-Zero%20(Even%20Free)-2A9D8F?style=flat-square)](https://11pixels.vn/pixpad/privacy/)
[![Bank-App Safe](https://img.shields.io/badge/AccessibilityService-None-2A9D8F?style=flat-square)](https://11pixels.vn/pixpad/privacy/)

> **One Phone. Every Screen.** Turn any Android 9+ phone into a hardware-level **120Hz Bluetooth HID Trackpad, Multi-Language Keyboard, Hold-to-Move Gyro Air Mouse, and Smart Macro Deck** for macOS, Windows, Linux, iPadOS, Steam Deck, and Google TV — with **zero companion server software**.

Built by **[11pixels](https://11pixels.vn)** (Kotlin + C++17 JNI, 16 KB ELF page-aligned, Target SDK 36).

---

## Why We Built PixPad (Solving 4 Real Pain Points)

Most "phone as PC mouse/keyboard" apps suffer from the same four frustrations:

| Problem with typical remote-mouse apps | How PixPad solves it |
| :--- | :--- |
| Requires installing background **Server software** on PC/Mac (blocked on work laptops; useless on BIOS, lock screens, iPads, or Smart TVs) | **Zero Server Software:** Uses native Android 9+ `BluetoothHidDevice` hardware emulation — pair once in standard Bluetooth Settings and control any OS immediately, including lock screens & BIOS. |
| Bloated **40–80 MB** APKs packed with ad SDKs & trackers | **362 KB** new-install size on Google Play (`681 KB .aab` with native debug symbols), **0 ads even on the Free tier**, **0 trackers**, **0 `AD_ID`**. |
| Demands `AccessibilityService` or Root/Shizuku (triggers banking app security warnings) | **0 Root · 0 Shizuku · 0 `AccessibilityService` · 0 GPS · 0 Foreground Service spam** — safe on primary phones with banking apps. |
| Jittery Java trackpads, battery-draining gyroscopes, or monthly subscriptions | **120Hz C++17 One-Euro Filter** + scroll inertia + **Hold-to-Move Gyro Air Mouse** (zero idle drain) + **$5.99 one-time Lifetime Pro** (no subscriptions). |

---

## Architecture Highlights

1. **Composite 161-byte HID Report Descriptor (C++17):**
   - Report ID 1: 6-Key Rollover (6KRO) Boot/Full Keyboard (`0x07`) + International IME scancodes (`かな/英数 0x88`, `¥ 0x89`, `変換 0x8A`, `無変換 0x8B`, `한/영 0x90`, `한자 0x91`).
   - Report ID 2: Relative Mouse (`X/Y`, Vertical Wheel, Horizontal AC Pan, 3 buttons).
   - Report ID 3: Consumer Control (`Back`, `Home`, `Play/Pause`, `Volume +/-`, `Mute`).
2. **Native C++17 Motion Engine (`libpixpad_core.so`, 11.2 KB stripped, 16 KB ELF aligned):**
   - Sub-pixel precision accumulator + non-linear acceleration curve + **One-Euro low-pass jitter filter** running at up to 120Hz.
   - Inertial scroll glide + deadzone-clamped gyroscope mapping for Air Mouse.
   - Compiled with `-O3 -fno-rtti -fno-exceptions -nostdlib++ -Wl,-z,max-page-size=16384`.
3. **Honest Text Input & LAN WebSocket Fallback (`:8765`):**
   - **Bluetooth HID Quick Type / `CLIP`:** Sends **ASCII** characters instantly (passwords, Wi-Fi keys, URLs, terminal commands, English search) because HID keyboards transmit hardware keycodes rather than Unicode.
   - **Vietnamese / Japanese / Korean:** Uses your host OS IME together with PixPad's built-in IME toggle keys (`かな/変換`, `한/영`, `Ctrl+Space`, `Cmd+Space`).
   - **Pro LAN WebSocket Fallback (`http://<phone-ip>:8765`):** Built-in zero-install local HTML5 receiver for older Android TV Boxes that disable Bluetooth HID input, supporting full **UTF-8** text input over local Wi-Fi.

---

## Pricing (Transparent, Zero Subscriptions)

- **Free Tier ($0 Forever — 100% Ad-Free):** 120Hz C++17 Bluetooth HID Trackpad, 1-finger tap/drag, 2-finger scroll & right-click, full QWERTY + F1–F12 + JP/KR IME keyboard, 1 saved host.
- **PixPad Pro Lifetime ($5.99 / ~149,000 VND one-time via Google Play Billing 8.1.0):** Smart Macro Deck (5 built-in OS profiles + custom macros), Hold-to-Move Gyro Air Mouse, 3-finger gestures & pinch-to-zoom, up to 16 saved hosts, LAN WebSocket `:8765` server.

---

## Join the 14-Day Google Play Closed Beta (Free Pro Lifetime Reward)

We are running our 14-day Google Play Closed Beta on Android 9+. Testers who stay opted-in for 14 days receive a **100% FREE PixPad Pro Lifetime promo code ($5.99 value)**:

1. **Join our shared Google Group (1-tap access to Play Store beta):** https://groups.google.com/g/11pixels-beta
2. **Register for Day-7 check-in & Day-14 Pro code via Telegram Bot:** https://t.me/elevenpixels_beta_bot?start=pixpad
3. **Full Beta Guide & Product Page:** https://11pixels.vn/en/beta/ · https://11pixels.vn/en/pixpad/
4. **Privacy Policy:** https://11pixels.vn/pixpad/privacy/

Found a bug or want to request a Macro profile for your OS/editor? Please open an **Issue** right here in this repository or email `nguyenthedinh.work@gmail.com`.

---

*Developed by 11PIXELS Household Business, Can Tho City, Vietnam (`11pixels`).*
