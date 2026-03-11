# Remote Mouse – Wiki

> A cross-platform remote mouse control application built with Flutter. Your Android phone becomes a full multi-gesture touchpad; your Windows or Linux desktop runs as a background TCP server and actually moves the cursor.

---

## Pages

| Page | Description |
|---|---|
| [Getting-Started](Getting-Started) | Installation, build instructions, and first-run guide |
| [Architecture](Architecture) | High-level design, component relationships, and data flow |
| [Networking-Protocol](Networking-Protocol) | TCP server, message format, and heartbeat details |
| [Gesture-Reference](Gesture-Reference) | Complete list of supported gestures on mobile |
| [Mouse-Control](Mouse-Control) | Platform-specific mouse control implementations (Windows / Linux) |
| [Keyboard-Support](Keyboard-Support) | Remote keyboard feature: typing text and pressing special keys |
| [Device-Discovery](Device-Discovery) | mDNS / Bonjour auto-discovery and manual IP fallback |
| [Settings-Configuration](Settings-Configuration) | All tunable parameters and how to change them |
| [Screens](Screens) | UI screen breakdown — Touchpad, Desktop, Keyboard, QR Scanner, Settings |
| [Contributing](Contributing) | Development workflow, adding gestures, platform notes |
| [Troubleshooting](Troubleshooting) | Common issues and solutions |

---

## Quick Facts

| Property | Value |
|---|---|
| Framework | Flutter (Dart) |
| Supported platforms | Android (mobile), Windows & Linux (desktop) |
| Default server port | **1978** |
| Discovery protocol | mDNS / Bonjour (`_remotemouse._tcp`) |
| Communication | TCP with newline-delimited JSON messages |
| State management | `provider` package (`RemoteMouseProvider`) |
| Mouse control (Linux) | `xdotool` |
| Mouse control (Windows) | Win32 FFI (`user32.dll`) with PowerShell fallback |
