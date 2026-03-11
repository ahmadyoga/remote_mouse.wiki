# Architecture

## Overview

Remote Mouse follows a **Provider-based** architecture. A single `RemoteMouseProvider` acts as the application's state hub and delegates work to four focused services.

```
┌──────────────────────────────────────────────────────────┐
│                        Flutter UI                        │
│  TouchpadScreen │ DesktopScreen │ KeyboardScreen │ …     │
└──────────────────────┬───────────────────────────────────┘
                       │ Provider.of<RemoteMouseProvider>
                       ▼
┌──────────────────────────────────────────────────────────┐
│               RemoteMouseProvider (ChangeNotifier)       │
│  • app mode (mobile / desktop)                           │
│  • connection state                                      │
│  • discovered devices list                               │
│  • settings (mouse/scroll sensitivity, etc.)             │
└──┬──────────┬──────────────┬───────────────┬─────────────┘
   │          │              │               │
   ▼          ▼              ▼               ▼
NetworkService  GestureService  DiscoveryService  MouseController
(TCP I/O)       (mobile gestures) (mDNS)          (OS mouse/KB)
```

## Component Responsibilities

### `RemoteMouseProvider`
- Singleton `ChangeNotifier` consumed by all screens.
- On **mobile mode**: initialises `GestureService` → pipes `MouseEvent` stream into `NetworkService.sendMouseEvent()`.
- On **desktop mode**: initialises `MouseControllerFactory.create()`, starts the TCP server, and pipes incoming `MouseEvent`s to the controller.
- Persists user settings via `SharedPreferences`.

### `NetworkService`
- Singleton TCP server / client.
- Desktop: binds `ServerSocket` on `InternetAddress.anyIPv4:port`; accepts one client at a time.
- Mobile: connects as a `Socket` client.
- Messages are newline-delimited JSON; an internal string buffer handles packet fragmentation.
- Maintains a 30-second heartbeat to detect stale connections.

### `GestureService`
- Singleton; translates raw Flutter gesture callbacks into `MouseEvent` objects.
- Handles: single-finger pan → cursor move, single tap → left click, double tap → double click, long press → right click, two-finger scroll, pinch zoom, rotation.
- Emits events on a broadcast `StreamController<MouseEvent>`.

### `DeviceDiscoveryService`
- Uses `multicast_dns` package to browse/announce `_remotemouse._tcp` services.
- Discovery times out after 5 seconds by default.
- Desktop side calls `announceService()` to publish the server on the local network.

### `MouseController` (abstract)
- `WindowsMouseController` – uses `dart:ffi` against `user32.dll` with a PowerShell fallback.
- `LinuxMouseController` – delegates to `xdotool`; batches mouse movements up to ~120 fps via an 8 ms timer.

## Data Flow (mobile → desktop)

```
User finger gesture
      │
      ▼
GestureService.onScaleUpdate() / onTap() / …
      │  emits MouseEvent
      ▼
NetworkService.sendMouseEvent()
      │  JSON over TCP (newline-delimited)
      ▼
NetworkService._processBufferedMessages()   (desktop side)
      │  parses MouseEvent
      ▼
RemoteMouseProvider._handleMouseEvent()
      │
      ├── moveMouse(dx, dy)
      ├── click(button)
      ├── scroll(direction)
      ├── handleGesture(type, data)
      └── handleKeyboard(action, text, key)
```

## App Startup Flow

```
main() → RemoteMouseApp (ChangeNotifierProvider)
              │
              ▼
         AppModeSelector
              │
         Platform.isDesktop? ──Yes──► DesktopScreen → provider.initialize(desktop)
              │
              No
              │
         Platform.isAndroid? ──Yes──► MobileApp → provider.initialize(mobile)
              │
              No
              │
         ModeSelectionScreen (manual selection)
```

## Directory Structure

```
lib/
├── main.dart                   # Entry point, mode routing
├── models/
│   ├── app_state.dart          # AppMode, ConnectionState, AppSettings, AppConstants
│   ├── device_info.dart        # DeviceInfo (name, ip, port) + JSON codegen
│   ├── device_info.g.dart      # Generated JSON serialization
│   ├── mouse_event.dart        # MouseEvent model + factory constructors
│   └── mouse_event.g.dart      # Generated JSON serialization
├── providers/
│   └── remote_mouse_provider.dart  # Central state & orchestration
├── services/
│   ├── discovery_service.dart      # mDNS browse/announce
│   ├── gesture_service.dart        # Gesture → MouseEvent translation
│   ├── mouse_control_service.dart  # OS mouse / keyboard control
│   └── network_service.dart        # TCP server & client
├── screens/
│   ├── touchpad_screen.dart        # Mobile touchpad UI
│   ├── desktop_screen.dart         # Desktop server dashboard
│   ├── keyboard_screen.dart        # Remote keyboard UI
│   ├── qr_scanner_screen.dart      # QR code connection
│   └── settings_screen.dart        # App settings
└── theme/
    └── app_theme.dart              # Dark green design system
```
