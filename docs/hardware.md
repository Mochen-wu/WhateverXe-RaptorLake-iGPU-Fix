# Test Hardware

Configuration of the machine this fix was developed and verified on (2026-12-03).

## System

| Item | Value |
|---|---|
| Model | ASUS ROG Strix G16 (G614JVR) |
| SMBIOS (OpenCore) | MacBookPro16,2 |
| CPU | Intel Core i9-14900HX, 2.42 GHz, 24 cores |
| Architecture | Raptor Lake-HX |
| Memory | 32 GB |
| Firmware | 2094.80.5.0.0 |
| macOS | 26.7.3 (25G342) |

## Graphics

| Item | Value |
|---|---|
| iGPU | Intel UHD Graphics, `8086:A788`, rev `0x04`, 1536 MB dynamic |
| dGPU | NVIDIA GeForce RTX 4060 Laptop, `10de:28e0`, 8 GB |
| Internal panel | TL160ADMP16-0, 1600×1000, eDP |
| External display (test) | TFM-P242MY, 1920×1080 @ 75 Hz |

Confirmed working display configurations after the fix:

- **Hybrid mode:** internal 1600×1000 @ 120 Hz + external 1920×1080 @ 75 Hz, both lit.
- **iGPU-only mode:** internal 1600×1000 @ 60 Hz and 120 Hz, lit, brightness adjustable.

## Panel EDID identity

The 120 Hz injection and part of the backlight path are keyed to this panel:

- Vendor: `0xA151`
- Product: `0x2021`

On a different panel the EDID timing and PWM parameters will most likely need to be
changed. The diagnostic properties in [diagnostics.md](diagnostics.md) will tell you
what the panel actually reports.

## Boot loader

- OpenCore, Lilu 1.7.2 loaded before WhateverXe.
- WhateverXe 0.8.7 (Raptor Lake iGPU fix build from this repo).
- AMFIPass mod. WhateverGreen is not enabled alongside WhateverXe.
