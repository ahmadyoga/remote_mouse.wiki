# Getting Started

## Prerequisites

| Requirement | Notes |
|---|---|
| Flutter SDK | ≥ 3.3.3 |
| Dart SDK | ≥ 3.3.3, < 4.0.0 |
| `xdotool` (Linux desktop only) | `sudo apt install xdotool` (Debian/Ubuntu) or `sudo pacman -S xdotool` (Arch) |

## Clone & Install Dependencies

```bash
git clone <repository-url>
cd remote_mouse
flutter pub get
flutter pub run build_runner build --delete-conflicting-outputs
```

## Build

### Android (mobile touchpad)
```bash
flutter build apk --release
# or run directly on a connected device
flutter run
```

### Linux Desktop (server)
```bash
flutter build linux --release
# or run in development
flutter run -d linux
```

### Windows Desktop (server)
```bash
flutter build windows --release
# or run in development
flutter run -d windows
```

A helper `build.sh` script is included at the project root for batch builds.

## Running for the First Time

1. **Desktop** – launch the built application; the TCP server starts automatically on port **1978** and the device announces itself via mDNS.
2. **Mobile** – open the app on Android; it will detect the platform and open the Touchpad screen automatically.
3. In the Touchpad screen tap the **settings / connection icon** to find and connect to the desktop.

> **Wayland users:** `xdotool` requires an X11 compositor (XWayland). If you are on a pure Wayland session, mouse control will not work without a native Wayland alternative.

## Platform Matrix

| Feature | Android | Windows | Linux |
|---|---|---|---|
| Touchpad (client) | ✅ | ❌ | ❌ |
| TCP Server (host) | ❌ | ✅ | ✅ |
| mDNS discovery | ✅ | ✅ | ✅ |
| Keyboard input | ✅ (sender) | ✅ (receiver) | ✅ (receiver) |
| QR code pairing | ✅ | ✅ | ✅ |
