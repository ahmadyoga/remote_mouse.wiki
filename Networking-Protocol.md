# Networking Protocol

## Transport

All communication uses **TCP** (plain, no TLS). The desktop opens a `ServerSocket` and accepts incoming connections. The mobile acts as the client. Only **one client** can be connected at a time — a new connection replaces the previous one.

Default port: **1978** (configurable via `AppConstants.defaultPort`).

## Message Format

Each message is a **JSON object followed by a newline (`\n`)** character. The newline acts as the message delimiter to handle TCP packet fragmentation.

```
{"dx": 15.0, "dy": -3.0}\n
{"click": "left"}\n
{"scroll": "up"}\n
```

The `NetworkService` maintains an internal string buffer (`_messageBuffer`) and splits on `\n` to extract complete messages before parsing.

## Message Types

### Cursor Movement
```json
{ "type": "move", "dx": <double>, "dy": <double> }
```
- `dx` / `dy` — pixel deltas pre-multiplied by `mouseSensitivity`.

### Click
```json
{ "type": "click", "click": "left" | "right" | "middle" }
```

### Scroll
```json
{ "type": "scroll", "scroll": "up" | "down" }
```

### Gesture
```json
{
  "type": "gesture",
  "gesture": "double_click" | "two_finger_scroll" | "three_finger_swipe" |
             "four_finger_swipe" | "pinch_zoom" | "rotate",
  "data": { ... }
}
```

**`two_finger_scroll` data:**
```json
{ "direction": "up" | "down", "amount": <double 1–10> }
```

**`pinch_zoom` data:**
```json
{ "scale": <double>, "scaleDiff": <double> }
```

**`three_finger_swipe` / `four_finger_swipe` data:**
```json
{ "direction": "left" | "right" | "up" | "down" }
```

### Keyboard
```json
{
  "type": "keyboard",
  "keyboard": "type" | "key" | "backspace" | "enter" | "space" | "tab" | "escape",
  "text": "<string>",   // present when action is "type"
  "key": "<string>"     // present when action is "key"
}
```

### Heartbeat
```json
{ "type": "heartbeat", "timestamp": <epoch_ms> }
```
- Sent by both sides every **30 seconds** (`AppConstants.heartbeatInterval`).
- If the receiver gets a heartbeat it echoes one back.

## Connection Lifecycle

```
Mobile                              Desktop
  │                                   │
  │─── Socket.connect(ip, port) ─────►│
  │                                   │  accept → _handleClientConnection()
  │◄── connectionState: connected ────│
  │                                   │
  │  ─── MouseEvent (JSON+\n) ───────►│  _handleClientData → _processBufferedMessages
  │                                   │  → _handleMouseEvent → MouseController
  │◄─── heartbeat ────────────────────│
  │─── heartbeat ─────────────────────►│
  │                                   │
  │─── Socket.close() ───────────────►│  onDone → disconnected
```

## Error Handling

| Scenario | Behaviour |
|---|---|
| Malformed JSON | Line is skipped; buffer continues processing |
| Buffer parse error | Buffer is reset to prevent cascading failures |
| Connection drop | `ConnectionState.disconnected` is broadcast; heartbeat stops |
| Server bind failure | `ConnectionState.error`; `errorMessage` is set on the provider |
