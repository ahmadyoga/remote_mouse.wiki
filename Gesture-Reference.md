# Gesture Reference

All gestures are detected on the mobile touchpad screen and translated by `GestureService`.

## Gesture Map

| Gesture | Action | Implementation |
|---|---|---|
| **1-finger move** | Move cursor | `onScaleUpdate` (pointerCount == 1) |
| **Single tap** | Left click | `onTap` → 300 ms wait → `click('left')` |
| **Double tap** | Double click | `onTap` × 2 within threshold → `gesture('double_click')` |
| **Long press** | Right click | `onLongPress` → `click('right')` |
| **2-finger vertical scroll** | Scroll up / down | `onScaleUpdate` (pointerCount == 2), vertical delta |
| **2-finger pinch** | Zoom in / out | `onScaleUpdate` (pointerCount == 2), scale delta |
| **2-finger rotate** | Rotate (app-defined) | `onScaleUpdate`, rotation > 0.1 rad |
| **3-finger tap** | Middle click | `onThreeFingerTap` |
| **3-finger swipe left** | Alt+Left (back) | `onThreeFingerSwipe('left')` |
| **3-finger swipe right** | Alt+Right (forward) | `onThreeFingerSwipe('right')` |
| **3-finger swipe up** | Win+Tab (task view) | `onThreeFingerSwipe('up')` |
| **3-finger swipe down** | Win+D (show desktop) | `onThreeFingerSwipe('down')` |
| **4-finger swipe left** | Ctrl+Win+Left (prev desktop) | `onFourFingerSwipe('left')` |
| **4-finger swipe right** | Ctrl+Win+Right (next desktop) | `onFourFingerSwipe('right')` |
| **4-finger swipe up** | Ctrl+Win+D (new desktop) | `onFourFingerSwipe('up')` |
| **4-finger swipe down** | Ctrl+Win+F4 (close desktop) | `onFourFingerSwipe('down')` |
| **Force press** | Middle click | `onForcePressStart` |

## Floating Buttons

The touchpad screen also provides floating action buttons:

| Button | Action |
|---|---|
| Left click icon | `simulateClick('left')` |
| Right click icon | `simulateClick('right')` |
| Scroll up icon | `simulateScroll('up')` |
| Scroll down icon | `simulateScroll('down')` |

## Sensitivity Settings

| Setting | Default | Effect |
|---|---|---|
| `mouseSensitivity` | 2.0× | Multiplies all cursor-move deltas |
| `scrollSensitivity` | 1.5× | Multiplies two-finger scroll amount |
| `reverseScroll` | false | Inverts scroll direction if true |
| `doubleClickThreshold` | 300 ms | Max time between taps for double-click |
| `tapTimeout` | 200 ms | Tap recognition window |
| `tapThreshold` | 10 px | Max movement before a tap becomes a drag |

## Adding a New Gesture

1. Add a handler method in `GestureService` that emits a `MouseEvent.gesture(...)`.
2. Wire the new gesture to the handler in `TouchpadScreen` (or wherever appropriate).
3. Handle the gesture type in `MouseController.handleGesture()` for both Windows and Linux.
4. Update the JSON protocol if a new `data` shape is needed.

See [Contributing](Contributing) for the full workflow.
