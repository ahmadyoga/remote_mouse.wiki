# Keyboard Support

The Remote Mouse app includes a remote keyboard feature. The mobile device acts as the keyboard input source; the desktop receives and types the text or key presses.

## Using the Keyboard Screen

1. Open the app on Android.
2. Navigate to the **Keyboard** screen (accessible from the touchpad screen toolbar).
3. Type normally — text is sent to the desktop in real time.
4. Use the special-key buttons (Backspace, Enter, Tab, Esc, arrow keys, F-keys) for precise control.

## Provider API

```dart
provider.typeText(String text);         // Send arbitrary text
provider.pressKey(String key);          // Send a named key
provider.pressBackspace();
provider.pressEnter();
provider.pressSpace();
provider.pressTab();
provider.pressEscape();
```

All methods call `sendKeyboardEvent()` which creates a `MouseEvent.keyboard(...)` and sends it over TCP.

## Protocol Message

```json
{
  "type": "keyboard",
  "keyboard": "type",
  "text": "Hello, World!"
}
```

```json
{
  "type": "keyboard",
  "keyboard": "key",
  "key": "Return"
}
```

## Desktop-Side Handling

### Windows
- **Text typing**: PowerShell `SendKeys.SendWait(text)` via `System.Windows.Forms`.
- **Key presses**: Same `SendKeys` with SendKeys-format strings (`{ENTER}`, `{TAB}`, etc.).
- Special characters (`\`, `"`, `$`, `` ` ``) are escaped before injection.

### Linux
- **Text typing**: `xdotool type --clearmodifiers '<text>'`
- **Key presses**: `xdotool key '<keyname>'`
- Key names follow X11 keysym names (e.g. `Return`, `BackSpace`, `Tab`).

## Key Name Reference

| Logical Key | Windows (`SendKeys`) | Linux (`xdotool`) |
|---|---|---|
| Enter | `{ENTER}` | `Return` |
| Backspace | `{BACKSPACE}` | `BackSpace` |
| Tab | `{TAB}` | `Tab` |
| Escape | `{ESC}` | `Escape` |
| Delete | `{DELETE}` | `Delete` |
| Home | `{HOME}` | `Home` |
| End | `{END}` | `End` |
| Page Up | `{PGUP}` | `Prior` |
| Page Down | `{PGDN}` | `Next` |
| Arrow Up | `{UP}` | `Up` |
| Arrow Down | `{DOWN}` | `Down` |
| Arrow Left | `{LEFT}` | `Left` |
| Arrow Right | `{RIGHT}` | `Right` |
| F1–F12 | `{F1}`–`{F12}` | `F1`–`F12` |
