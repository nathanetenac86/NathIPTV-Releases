# NathIPTV

Custom lightweight Kotlin & Jetpack Compose IPTV player built for Android phones, tablets, Android TV / Google TV, and Android car head units.

## Features
- **Media3 Live Streaming & Audio Focus:** Smooth playback engine that automatically pauses background music apps when a stream starts and resumes cleanly.
- **Picture-in-Picture (PiP):** Keep watching live TV in a floating mini-window while navigating other apps or your car head unit screen.
- **Swipe Gestures & Quick Channel Zapping:**
  - **Swipe Left / Right:** Switch smoothly to the next or previous channel.
  - **Swipe Up / Down:** Adjust screen brightness and volume directly on screen.
  - **Single Tap:** Show or hide the Now & Next HUD overlay.
- **Now & Next HUD & EPG Info:** Auto-hiding channel banner displaying channel logo, current and upcoming program info, a persistent red/gray Favorite heart toggle, and a 450ms Center D-Pad long-hold shortcut.
- **Top Favorites Notification:** Auto-dismissing top-center pill alert confirming whenever a channel is added to or removed from Favorites.
- **Channel Guide Drawer:** Slide-over guide with `All` and `Favorites` tabs and a slim flush-left edge handle tab.
- **Multi-Server & Playlist Support:** Switch between configured IPTV servers/playlists in Settings with separate per-server Favorites lists and last-channel recall.
- **D-Pad, Steering Wheel & Bluetooth Controls:** Full Android TV remote navigation, steering wheel channel buttons, and Bluetooth media controls (play/pause, next/previous, and double-tap fast channel scrolling).
- **Portrait & Landscape Modes:** Adaptive layout supporting both Portrait (16:9 player with bottom channel guide) and Landscape (full-screen player with overlay drawer).
- **Built-In GitHub Update Checker:** Check `NathIPTV-Releases` directly inside Settings for new APK updates.

## Controls Reference

| Action | Touch Screen | TV Remote (D-Pad) | Bluetooth / Steering Wheel |
| :--- | :--- | :--- | :--- |
| **Next / Previous Channel** | Swipe Left / Right | D-Pad Up / Down (or CH+ / CH-) | Next / Prev Track (Double-tap for fast scroll) |
| **Show / Hide Now & Next HUD** | Single Tap | Center / Enter / OK | Play / Pause |
| **Toggle Favorite** | Tap Heart icon on HUD | Hold Center / Enter (450ms) on HUD | — |
| **Open / Close Channel Guide** | Tap edge handle | D-Pad Left / Menu / Guide | — |
| **Open Settings** | Tap Gear icon | D-Pad Right | — |
| **Brightness / Volume** | Swipe Up / Down (Left / Right side) | Volume Keys | Volume Keys |

## Installation
1. Go to [**Releases**](https://github.com/nathanetenac86/NathIPTV-Releases/releases/latest) and download the latest APK (e.g., `NathIPTV-v1.0.5-vc6.apk`).
2. Open the downloaded APK on your Android phone, tablet, Android TV / Google TV, or Android car head unit.
3. If prompted, allow **Install unknown apps** for your browser or file manager, then tap **Install**.
4. Configure your playlist/server in **Settings**; future updates can also be checked directly from **Settings**.
