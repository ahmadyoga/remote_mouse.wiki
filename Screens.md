# Screens

## TouchpadScreen (`touchpad_screen.dart`)

The primary mobile interface. Takes up the full screen.

**Layout:**
- **Top bar** – connection status badge, settings button, keyboard button, disconnect button.
- **Touchpad area** – the large black gesture-detection zone (the entire remaining screen).
- **Floating buttons** – left click, right click, scroll up, scroll down (positioned at the right edge).

**Gesture Wiring:**

The screen wraps the touchpad area in a `GestureDetector` (for tap / long-press) and a `Listener`+`RawGestureDetector` (for multi-touch scale events). All events are forwarded to `RemoteMouseProvider`.

**Connection Flow:**

- If not connected, shows a connect prompt / device list overlay.
- After connecting, the touchpad becomes active immediately.

---

## DesktopScreen (`desktop_screen.dart`)

The server dashboard shown on Windows and Linux.

**Layout:**
- **Status card** – server running indicator, IP address, port.
- **Connection card** – shows connected client IP or "waiting for connection".
- **Start / Stop button** – manually controls the TCP server.
- **Event log** – scrolling list of received mouse events (for debugging).

**Auto-start:** The server starts automatically when `provider.initialize(desktop)` is called during app launch.

---

## KeyboardScreen (`keyboard_screen.dart`)

A remote keyboard overlay shown on mobile.

**Layout:**
- **Text field** – captures keyboard input.
- **Special key row** – Backspace, Enter, Tab, Esc buttons.
- **Extended key rows** – arrow keys, function keys (F1–F12), Home/End/PgUp/PgDn.
- **Send button** – flushes the text field content via `provider.typeText()`.

Opened from `TouchpadScreen` via the keyboard icon button in the top bar.

---

## QrScannerScreen (`qr_scanner_screen.dart`)

Allows device pairing via QR code instead of manual IP entry.

**Mobile flow:**
1. Screen opens the device camera via `qr_code_scanner`.
2. Scans the QR code displayed on the desktop.
3. Parses IP and port from the QR payload.
4. Calls `provider.connectToIP(ip, port)`.

**Desktop flow:**
1. Desktop generates a QR code with `qr_flutter` encoding `remotemouse://<ip>:<port>`.
2. Displays the QR code in a dialog for the mobile to scan.

---

## SettingsScreen (`settings_screen.dart`)

User preferences panel, accessible from `TouchpadScreen`.

**Sections:**
- **Sensitivity** – sliders for mouse sensitivity (0.5–5.0×) and scroll sensitivity (0.5–5.0×).
- **Gestures** – toggle for Reverse Scroll; double-click threshold slider.
- **Connection** – server port field, manual IP connection form.
- **About** – version info, links to docs.

Changes are applied immediately and saved to `SharedPreferences` via `provider.updateSettings(...)`.
