# Device Discovery

Remote Mouse supports two ways to connect the mobile client to the desktop server.

## Automatic Discovery (mDNS / Bonjour)

The desktop announces itself on the local network using the `multicast_dns` Dart package. The mobile browses for the same service type.

| Property | Value |
|---|---|
| Service type | `_remotemouse._tcp` |
| mDNS label | `Desktop-Remote-Mouse._remotemouse._tcp.local` |
| Discovery timeout | **5 seconds** (configurable via `AppConstants.discoveryTimeout`) |

### How it Works

**Desktop (announce)**
```
DeviceDiscoveryService.announceService(port, deviceName)
  → MDnsClient.start()
  → Builds hostname: '<deviceName>._remotemouse._tcp.local'
  → Resolves own IPv4 address from NetworkInterface.list()
  → Publishes PTR + SRV records
```

**Mobile (discover)**
```
DeviceDiscoveryService.startDiscovery()
  → MDnsClient.start()
  → Queries PtrResourceRecord for '_remotemouse._tcp'
  → For each PTR result, queries SrvResourceRecord
  → Emits DeviceInfo(name, ip, port) on deviceStream
  → Timer expires after discoveryTimeout → stopDiscovery()
```

**Provider Integration**
```dart
provider.startDiscovery()
  → _discoveryService.deviceStream.listen(...)
  → Adds unique devices to discoveredDevices list
  → notifyListeners() → UI updates
```

## Manual Connection

If automatic discovery fails (e.g. router blocks mDNS), you can enter the server IP and port manually:

```dart
provider.connectToIP(String ip, int port)
```

This wraps the IP/port in a `DeviceInfo` object and calls `connectToDevice()`, which triggers `NetworkService.connectToServer()`.

## QR Code Pairing

The `QrScannerScreen` allows the desktop to display a QR code encoding its IP and port. The mobile scans it using the device camera via the `qr_code_scanner` package, then connects automatically.

## Troubleshooting Discovery

| Problem | Solution |
|---|---|
| No devices appear | Ensure both devices are on the same Wi-Fi network |
| Router blocks mDNS | Use Manual IP connection |
| Firewall blocks port 1978 | Open/allow port 1978 on desktop firewall |
| Discovery only works once | Restart discovery (pull-to-refresh or re-open screen) |
