# net_tracer

A Windows desktop tool for exploring your own network: see what's connected, what Wi-Fi and Bluetooth devices are nearby, and how your connection is performing. No terminal needed.

Built with Python and Tkinter. Runs as a normal app window, or as a standalone `.exe`.

<!-- Add a screenshot here: ![net_tracer](screenshot.png) -->

## Features

**Overview**
- Your IP, subnet, router (default gateway), DNS and DHCP servers, public IP, and all network adapters.

**Devices**
- Scans your subnet and lists IP, MAC, vendor, and hostname for each device.
- Shows online/offline status and when each device was first seen.
- Name devices yourself, hide ones you don't care about, and export to CSV.
- Port check on a selected device (common ports only).
- Optional auto-rescan on a timer, with an alert when a new device appears.
- Live latency monitor with a graph for a selected device.
- Vendor lookup from MAC addresses, with a small built-in list and an optional download of the full IEEE list.

**Bluetooth**
- Live scan for nearby Bluetooth LE devices (passive listening only).
- Signal-strength graph for a selected device, useful for working out which direction a device is in.
- "Looks like" guesses such as earbuds, smartwatch, or tracker, based on what the device advertises.
- Your own labels for devices, a beep when a new device appears, and CSV export.
- List of paired devices known to Windows.

**Wi-Fi**
- Current connection details and every network in range, with signal, channel, band, and security.
- Shows which of channels 1, 6, and 11 is least crowded on 2.4 GHz.

**Nearby**
- Network devices, Wi-Fi networks, and Bluetooth devices combined in one live list.

**Traceroute**
- Hop-by-hop table with three round-trip times per hop, resolved hostnames, and a bar chart that highlights the biggest latency jump.

**Tests**
- DNS response times for your DNS servers and public ones.
- Download speed test.

**General**
- Dark mode, and remembers window size, last tab, and theme.
- "Export everything" saves one JSON or text report.

## Requirements

- Windows 10 or 11
- Python 3.8+ (only needed to run from source or build the `.exe`)
- `bleak` for Bluetooth scanning: `pip install bleak`
- A Bluetooth adapter that supports Bluetooth LE, switched on in Windows
- Windows Location access turned on if you want the Wi-Fi tab to list nearby networks

## Run it

Double-click `net_tracer.pyw`. It opens with no terminal window.

## Build a standalone .exe

Keep `build_exe.bat`, `net_tracer.pyw`, and `icon.ico` in the same folder and run `build_exe.bat`. The app is created at `dist\net_tracer.exe` and doesn't need Python to run.

The `.exe` is unsigned, so Windows or antivirus software may show a warning the first time.

## Files it creates

Saved next to the app:

| File | Contents |
| --- | --- |
| `app_settings.json` | Window size, last tab, theme, Bluetooth labels |
| `device_state.json` | Device names and hidden entries |
| `oui_cache.json` | Full vendor list (only if you click "Update vendor list") |
| `net_tracer_error.log` | Crash details, only if the app crashes |

Exports contain MAC addresses and your public IP, so share them carefully.

## Limitations

- Windows only. It relies on Windows tools such as `ipconfig`, `arp`, `netsh`, and `tracert`.
- Bluetooth scanning sees only Bluetooth LE devices that are broadcasting. Many phones, watches, and trackers use randomised addresses, so the number of entries is usually higher than the number of real devices.
- Bluetooth does not expose IP addresses. Linking a Bluetooth device to a network device is only possible by name or manufacturer.
- The built-in vendor list is small. Click "Update vendor list" for full coverage.
- "First seen" times reset each time the app restarts.

## Responsible use

Only scan networks you own or are authorised to test. The Bluetooth scan is passive, but it still picks up other people's devices, so don't use it to track individuals.

## License

Add a license of your choice before publishing (for example MIT).
