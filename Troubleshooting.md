# Troubleshooting

## Connection Problems

### Mobile can't find the desktop automatically

| Cause | Fix |
|---|---|
| Different Wi-Fi networks | Connect both devices to the same router/AP |
| Router blocks mDNS (multicast) | Use **Manual IP** connection instead |
| Discovery timeout too short | Hold/re-trigger discovery; default is 5 s |
| Desktop server not started | Verify the desktop app shows "Server Running" |

### Mobile shows "Connection Failed"

1. Check that port **1978** is not blocked by a firewall.
2. On Linux: `sudo ufw allow 1978/tcp`
3. On Windows: add an inbound rule in Windows Defender Firewall for port 1978.
4. Try connecting via manual IP to confirm the port is reachable.

### Connection drops after a few seconds

- The heartbeat is set to 30 seconds. If the OS aggressively kills background processes, Wi-Fi may power-save the socket.
- Keep the mobile screen on while using the touchpad.
- Disable Wi-Fi power saving on the mobile device (developer options).

---

## Mouse Control Problems

### Cursor doesn't move on Linux

1. **Install xdotool**: `sudo apt install xdotool`
2. **Verify xdotool works**: `xdotool mousemove_relative -- 10 10` (cursor should move).
3. **Wayland session**: `xdotool` requires X11. On pure Wayland it won't work. Use XWayland or switch to an X11 session.
4. Check logs from the desktop app for `xdotool not available` messages.

### Cursor is too fast or too slow

Adjust **Mouse Sensitivity** in the Settings screen. The default is `2.0×`.

### Scroll doesn't work as expected

- Adjust **Scroll Sensitivity** in settings.
- Enable **Reverse Scroll** if the direction feels backwards.

### Clicks register a double-click when only single-clicking

Increase the **Double-click Threshold** in settings (default 300 ms). A higher value gives more time between taps before they're detected as a double-click.

---

## Build Problems

### `build_runner` fails

```bash
flutter pub run build_runner clean
flutter pub run build_runner build --delete-conflicting-outputs
```

### Flutter SDK version mismatch

The project requires Flutter ≥ 3.3.3 / Dart ≥ 3.3.3. Run:

```bash
flutter upgrade
flutter --version
```

### Windows: FFI initialization failed

This is non-fatal — the app automatically falls back to PowerShell. If PowerShell commands also fail, check that `powershell.exe` is in your `PATH` and that execution policy allows running scripts:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

---

## Performance Problems

### High latency between gesture and cursor movement

- Ensure both devices are on a fast 5 GHz Wi-Fi band.
- Reduce **Mouse Sensitivity** to send smaller deltas (fewer re-draws).
- On Linux, the 8 ms batching timer limits overhead to ~120 events/sec. This is optimal and should not be reduced further.

### App is sluggish on old Android devices

- Close other apps to free memory.
- Consider reducing the touchpad gesture detection complexity (disable pinch/rotate if not needed).

---

## Logging

The desktop app prints received mouse events to stdout. Run from the terminal to see live logs:

```bash
flutter run -d linux 2>&1 | tee remotemouse.log
```

On Android, use `flutter logs` or Android Studio's logcat to capture events from the mobile side.
