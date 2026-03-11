# Contributing

## Development Setup

```bash
git clone <repository-url>
cd remote_mouse
flutter pub get
flutter pub run build_runner build --delete-conflicting-outputs
```

Run on a connected Android device:
```bash
flutter run
```

Run on Linux desktop:
```bash
flutter run -d linux
```

## Project Conventions

- **Singletons via factory constructors** – all services use `static final _instance` + `factory()` pattern. Do not call multiple instances.
- **State in the Provider** – UI logic that depends on app state must go through `RemoteMouseProvider`, not directly in screens.
- **Async mouse calls** – use `Process.run` (async) rather than `Process.runSync` for OS commands to keep the Dart UI thread responsive.
- **JSON models** – use `json_serializable` + `build_runner` for any new model classes. Run `build_runner build` after changes.

## Code Generation

After editing `*.dart` files annotated with `@JsonSerializable`:

```bash
flutter pub run build_runner build --delete-conflicting-outputs
```

## Adding a New Gesture

1. **`GestureService`** – add a handler method that emits a `MouseEvent.gesture('my_gesture', data: {...})`.
2. **`TouchpadScreen`** – wire the new Flutter gesture callback to the new service method.
3. **`MouseController`** (both Windows and Linux implementations) – handle `'my_gesture'` in `handleGesture()`.
4. **[Gesture-Reference](Gesture-Reference)** wiki page – document the new gesture.

## Adding a New Platform

1. Create `<Platform>MouseController implements MouseController` in `mouse_control_service.dart`.
2. Add the platform branch in `MouseControllerFactory.create()`.
3. Create the Flutter platform folder (e.g. `macos/`) using `flutter create --platforms=macos .`.
4. Update `AppModeSelector` in `main.dart` if the platform logic changes.
5. Update [Getting-Started](Getting-Started) and [Mouse-Control](Mouse-Control) wiki pages.

## Testing

```bash
# Unit tests
flutter test

# Run on a specific device
flutter run -d <device-id>
```

Use `flutter devices` to list connected devices.

## Pull Request Checklist

- [ ] Code runs without errors on Android + at least one desktop platform.
- [ ] New gestures are documented in [Gesture-Reference](Gesture-Reference).
- [ ] New protocol message types are documented in [Networking-Protocol](Networking-Protocol).
- [ ] `build_runner` output files (`*.g.dart`) are up to date and committed.
- [ ] Settings changes respect `AppConstants` defaults and persist via `SharedPreferences`.

## Future Enhancements (Roadmap)

- [ ] System tray integration (desktop)
- [ ] Auto-start on system boot
- [ ] End-to-end encryption / secure pairing codes
- [ ] Multiple simultaneous client connections
- [ ] Gesture customization UI
- [ ] macOS support
- [ ] iOS support
- [ ] Load test / performance benchmarks for high-frequency mouse events
