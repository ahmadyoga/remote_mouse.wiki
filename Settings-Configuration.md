# Settings & Configuration

## AppConstants (Hard-Coded Defaults)

Defined in `lib/models/app_state.dart`. These are compile-time constants — change them and rebuild.

| Constant | Value | Description |
|---|---|---|
| `defaultPort` | `1978` | TCP server port |
| `serviceName` | `_remotemouse._tcp` | mDNS service type |
| `connectionTimeout` | 10 s | Socket connect timeout |
| `discoveryTimeout` | 5 s | mDNS scan duration |
| `heartbeatInterval` | 30 s | Keep-alive ping interval |
| `mouseSensitivity` | `2.0` | Default cursor speed multiplier |
| `scrollSensitivity` | `1.5` | Default scroll speed multiplier |
| `tapTimeout` | 200 ms | Tap recognition window |
| `tapThreshold` | 10 px | Max jitter to still count as a tap |
| `doubleClickThreshold` | 300 ms | Max gap between taps for double-click |
| `pairingCodeLength` | `6` | Characters in pairing code (future) |
| `pairingTimeout` | 2 min | Pairing code expiry (future) |

## User-Adjustable Settings (AppSettings)

These are persisted with `SharedPreferences` and editable from the **Settings screen**.

| Setting | Key | Default | Description |
|---|---|---|---|
| Mouse Sensitivity | `mouse_sensitivity` | 2.0 | Cursor speed multiplier |
| Scroll Sensitivity | `scroll_sensitivity` | 1.5 | Scroll speed multiplier |
| Double-click Threshold | `double_click_threshold` | 300 ms | Double-tap detection window |
| Reverse Scroll | `reverse_scroll` | false | Invert scroll direction |

### Changing Settings Programmatically

```dart
// Full settings update
provider.updateSettings(AppSettings(
  mouseSensitivity: 3.0,
  scrollSensitivity: 2.0,
  reverseScroll: true,
));

// Individual updates
provider.updateMouseSensitivity(3.0);
provider.updateScrollSensitivity(2.0);
provider.updateDoubleClickThreshold(250);
provider.updateReverseScroll(true);
```

All update methods persist to `SharedPreferences` and call `notifyListeners()`.

## Server Port

The port can be changed via `provider.setServerPort(int port)` before starting the server. Changing it while the server is running has no effect until the server is restarted.

## Settings Persistence

Settings are loaded in `provider.initialize()` → `_loadSettings()` from `SharedPreferences`. If a key is missing (first run), the `AppConstants` defaults are used.

## Design Token Reference

The app uses a centralized design system in `lib/theme/app_theme.dart`.

### Color Palette (`AppColors`)

| Token | Hex | Usage |
|---|---|---|
| `background` | `#0D1117` | Scaffold background |
| `surface` | `#161B22` | Cards, app bar |
| `surfaceLight` | `#21262D` | Input fields |
| `surfaceBright` | `#2D333B` | Dividers, inactive tracks |
| `primary` | `#4CAF50` | Buttons, accents |
| `primaryLight` | `#00E676` | Highlights, FAB icons |
| `primaryDark` | `#388E3C` | Pressed state |
| `connected` | `#4CAF50` | Connected status |
| `connecting` | `#FFA726` | Connecting status |
| `error` | `#EF5350` | Error state |
| `disconnected` | `#78909C` | Idle state |
| `textPrimary` | `#E6EDF3` | Main text |
| `textSecondary` | `#8B949E` | Subtitle text |
| `textTertiary` | `#484F58` | Hint / placeholder text |
