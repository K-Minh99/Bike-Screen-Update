# Bike Screen OTA

OTA artifacts for TPMS Main, ESP32 with the screenBike 8 MiB partition layout.

- Firmware: **v1.2.37**, build **2026121101**.
- Binary size: **2589248 bytes**.
- Compatible SUB protocol: **2**.
- Firmware source is maintained locally and is not published here.

## Current release

Calibrate Main battery percentage for the installed 1200 mAh cell using measured charge/discharge cycles. Replace the discharge curve, remove the long 100-percent discharge hold, and retain 0 percent at 3.00 V raw ADC. Use stage-dependent charging compensation with bounded learning from valid unplug windows and an observed-time CV taper. Smooth plug/unplug transitions; confirm full charge from the charger IC; reconcile fresh voltage after sleep/reset. Sample every 5 seconds on external power and every 30 seconds on battery, with fast edge/low-voltage checks. Includes the validated synchronized NimBLE timer shutdown fix for reliable BLE-to-AP transitions. Keeps all 40 screens, three thermal chart pairs, SHT40, saved settings, and history. Percentage remains a voltage-based estimate and needs independent validation on the next real cycle.

AP Display settings let you choose any of 40 live screens: Compact/Trend plus
18 additional pairs, including calendar, clocks, instruments, voltage dashboards and three thermal chart pairs.
Mix screens across styles, then choose timed cycling or single-tap navigation.
Timed mode uses per-screen durations (Compact 5/5 seconds; all other pairs 5/10 seconds). Tap mode
holds the current screen until a valid single tap while the bike is stable.
While stable, double tap to show a local confirmation prompt. When vibration
settles and the display says it is ready, begin one fresh single tap within one
second to open AP. The prompt closes after five seconds if vibration never
settles. Wi-Fi stays off and BLE continues until confirmation; a timeout
restores the same page. Existing settings are preserved during migration.
During a trip or its ten-second summary, AP can be opened without external
power. When parked outside that window, connect the charger before the gesture.
The AP pressure setting switches between bar and PSI; stored alarm limits remain
in bar so changing the display unit preserves existing thresholds.

## Update

Open AP settings on Main, choose Device, scan/connect to a 2.4 GHz Wi-Fi
network, then select Check for updates and Update when a newer build exists.
Wi-Fi Internet is enabled only on request while in AP and switches off after
60 seconds of inactivity. Normal operation keeps Wi-Fi off.

To install this interface for the first time, flash via USB or use the existing
manual firmware upload in AP. Manual upload remains under the expandable
advanced section in the new interface. Keep Main powered during installation.

## Artifacts

`manifest.json` identifies the version, build, target, SUB protocol, byte count
and SHA-256. Its firmware URL is pinned to an immutable commit so a newer
publication cannot change a download already being installed. Main verifies
HTTPS, size and SHA-256 before selecting the new application partition.

Current binary SHA-256: `6b4a4b3961f488666497e1d5a8da5fe6d5912a69afcde91b8f96888c6194e4e4`.

This build was compiled for Main. Successful OTA and Wi-Fi/AP behavior still
need confirmation on the actual board.
