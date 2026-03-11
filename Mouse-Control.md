# Mouse Control

## Overview

The abstract `MouseController` interface (`mouse_control_service.dart`) defines the contract for all platform-specific implementations. The concrete class is chosen at runtime by `MouseControllerFactory.create()`.

```dart
abstract class MouseController {
  void moveMouse(double dx, double dy);
  void click(String button);          // 'left' | 'right' | 'middle'
  void scroll(String direction, {double amount = 1.0});
  void handleGesture(String gestureType, {Map<String, dynamic>? data});
  void handleKeyboard(String action, {String? text, String? key});
  void dispose();
}
```

---

## Windows (`WindowsMouseController`)

Uses **Dart FFI** to call `user32.dll` directly. Falls back to **PowerShell** if FFI initialisation fails.

| Operation | FFI method | Win32 flags |
|---|---|---|
| Move cursor | `GetCursorPos` + `SetCursorPos` | — |
| Left click | `mouse_event` | `0x0002` down / `0x0004` up |
| Right click | `mouse_event` | `0x0008` down / `0x0010` up |
| Middle click | `mouse_event` | `0x0020` down / `0x0040` up |
| Scroll | `mouse_event` | `MOUSEEVENTF_WHEEL = 0x0800`, delta ±120 |

### PowerShell Fallback
When FFI fails, every operation is executed via `Process.runSync('powershell', [...])`. The scripts use inline C# (`Add-Type`) backed by `user32.dll` imports.

### 3-Finger Swipe Mappings (Windows)
| Direction | Key Combo | Effect |
|---|---|---|
| Left | Alt+Left | Browser back |
| Right | Alt+Right | Browser forward |
| Up | Win+Tab | Task view |
| Down | Win+D | Show desktop |

### 4-Finger Swipe Mappings (Windows)
| Direction | Key Combo | Effect |
|---|---|---|
| Left | Ctrl+Win+Left | Switch to previous virtual desktop |
| Right | Ctrl+Win+Right | Switch to next virtual desktop |
| Up | Win+Ctrl+D | Create new virtual desktop |
| Down | Win+Ctrl+F4 | Close current virtual desktop |

---

## Linux (`LinuxMouseController`)

Delegates all operations to **`xdotool`** (must be installed separately). Calls are made asynchronously via `Process.run` to avoid blocking the Dart event loop.

### Movement Batching

Mouse movements are **batched** to reduce the number of `xdotool` processes spawned:

- Incoming `(dx, dy)` deltas are accumulated in `_pendingDx` / `_pendingDy`.
- A `Timer` fires after **8 ms** (~120 fps) and flushes the accumulated delta as a single `xdotool mousemove_relative` call.
- Movements smaller than **0.1 px** are discarded to eliminate noise.

### xdotool Commands

| Operation | Command |
|---|---|
| Move cursor | `xdotool mousemove_relative -- <dx> <dy>` |
| Left click | `xdotool click 1` |
| Right click | `xdotool click 3` |
| Middle click | `xdotool click 2` |
| Scroll up | `xdotool click [--repeat N] 4` |
| Scroll down | `xdotool click [--repeat N] 5` |
| Type text | `xdotool type --clearmodifiers '<text>'` |
| Key press | `xdotool key '<keyname>'` |

### Key Name Mapping (Linux)
| Action | xdotool key |
|---|---|
| Backspace | `BackSpace` |
| Enter | `Return` |
| Tab | `Tab` |
| Escape | `Escape` |
| Arrow keys | `Left`, `Right`, `Up`, `Down` |
| Function keys | `F1`–`F12` |

---

## Extending Mouse Control

To add a new platform (e.g. macOS):

1. Create `MacOSMouseController implements MouseController` in `mouse_control_service.dart`.
2. Add a branch in `MouseControllerFactory.create()`:
   ```dart
   } else if (Platform.isMacOS) {
     return MacOSMouseController();
   }
   ```
3. Implement all five interface methods.
