# WhateverXe — Raptor Lake iGPU Internal Display Fix

**Internal display bring-up and backlight/brightness repair for Intel UHD (Raptor Lake-HX) iGPU on macOS, for both hybrid and iGPU-only modes.**

Developed with **WorkBuddy AI** on real hardware. Verified 2026-12-03.

> This project documents a device-specific fix and ships the source patch. It is a
> companion to — not a replacement for — the upstream
> [b00t0x/WhateverXe](https://github.com/b00t0x/WhateverXe). Credits go to the
> upstream author for all underlying logic.

---

## What this fixes

On an ASUS ROG Strix G16 (G614JVR, i9-14900HX / Intel UHD `8086:A788` / RTX 4060),
the internal eDP panel has three separate problems. This patch addresses all of them
in a single `WhateverXe.kext` that works in **both** GPU modes:

| Mode | Before | After |
|---|---|---|
| Hybrid (dGPU powered) | Internal display OK | OK, brightness adjustable |
| iGPU-only (Armoury Crate, dGPU off) | Black panel, no backlight | Lit, brightness adjustable |

The three fixes:

1. **eDP panel bring-up.** This board reports as RPL-HX and `selectProfile()` lands on
   the ADL-S display adapter, while the TGL donor framebuffer still drives the panel.
   The internal-eDP repair was gated on `adapter == TGL`, so it never installed.
   The patch admits the ADL-S adapter when firmware describes one internal eDP panel
   on the native PPS0 backend. Also clamps BDB40 to `0xFF`, handles DDI conflict by
   selecting first, and fixes sink reset / PG issues.

2. **Refresh-rate injection.** Adds a 120 Hz DTD to the panel EDID (vendor `0xA151`,
   product `0x2021`) with checksum recomputation, so macOS exposes a refresh-rate
   selector. **Currently only 60 Hz and 120 Hz are implemented / verified.**

3. **Backlight & brightness in iGPU-only mode.** This is the main subject of this repo —
   see [Why iGPU-only loses backlight](#why-igpu-only-loses-backlight).

---

## Why iGPU-only loses backlight

Switching the machine to iGPU-only changes which endpoint actually controls the panel
backlight:

- **Hybrid mode:** the EC `MBDF` register (`0xFE700BDF`, exposed by OEM SSDT5 `_BCM`)
  is the control endpoint. Writing it works and brightness is adjustable.
- **iGPU-only mode:** the EC write and readback still succeed, but they no longer drive
  the LEDs. The panel is switched to **PWM-pin mode**. Its DPCD capability byte
  (`0x701 = 0x9B`) has bit 2 clear, so it does **not** support AUX backlight enable;
  writes to `0x720/0x721` are ACKed but never latch. Meanwhile the SoC PWM fuse bit
  reads 0 in this mode, so the stock driver refuses to initialise PWM — the panel
  waits for a PWM signal that never arrives. Result: faint image, no backlight.

### The fix

Drive the **SoC PWM pin** instead of AUX, in a way that survives modeset:

- Re-read the live PWM registers and re-select the panel PWM config.
- Write `0xC8250` (enable + polarity) and `0xC8258` (16-bit duty) on every brightness
  change.
- Put the TCON back into PWM mode by clearing the AUX-enable bit in DPCD `0x721`.
- Remove the three PWM `fuse` gates that reject this panel in iGPU-only mode.
  In hybrid mode the fuse bit reads 1, so behaviour there is unchanged.
- Re-apply the remembered brightness right after `LightUpEDP`, so every modeset
  (cold start, 60 ↔ 120 switch) restores the backlight automatically — no restart
  and no manual slider nudge needed.

---

## Verified results

| Scenario | Result | Key evidence |
|---|---|---|
| Hybrid, 120 Hz | lit, brightness adjustable | EC `MBDF` writes (DPCD mode) |
| iGPU-only, 120 Hz | lit, brightness adjustable | `WEXBLPWMValid=1`, `FixApplied=268`, `Fails=0` |
| iGPU-only, switch to 60 Hz | lit, brightness adjustable | `FixApplied=380` (keeps growing), `Fails=0`, `ModeRb=0` |

`FixApplied` keeps increasing across modesets while `Fails` stays at 0 — the
auto-restore path works in both directions and the brightness slider is functional
in both modes.

---

## Tested hardware / environment

- **Machine:** ASUS ROG Strix G16 G614JVR (`MacBookPro16,2` SMBIOS)
- **CPU:** Intel Core i9-14900HX (Raptor Lake-HX, 24 cores)
- **iGPU:** Intel UHD Graphics, PCI `8086:A788`, rev `0x04`
- **dGPU:** NVIDIA GeForce RTX 4060 Laptop, `10de:28e0`
- **Panel:** TL160ADMP16-0, 1600×1000 native; 120 Hz via EDID injection
- **macOS:** 26.7.3 (25G342)
- **Memory:** 32 GB
- **OpenCore** with Lilu 1.7.2; AMFIPass mod

See [docs/hardware.md](docs/hardware.md) for details and
[docs/boot-args.md](docs/boot-args.md) for the boot arguments used.

---

## Boot arguments used by this setup

```
-wex-edp-fix-training -wex-ddi-conflict-select-first -wex-g614-120hz
```

The backlight fix is **enabled by default** and needs no boot argument. See
[docs/boot-args.md](docs/boot-args.md) for the full set used on the test machine.

---

## Repository layout

```
.
├── README.md                                  # this file
├── LICENSE                                    # BSD-3-Clause, inherited from upstream
├── patches/
│   ├── wex-0.8.7-raptorlake-igpu-backlight.patch   # full source patch vs upstream 0.8.7
│   └── wex-0.8.7-g614jvr-120hz.patch               # 120 Hz EDID injection (standalone reference)
├── docs/
│   ├── hardware.md                            # test machine configuration
│   ├── boot-args.md                           # boot arguments and their meaning
│   ├── diagnostics.md                         # ioreg diagnostic properties
│   └── applying-the-patch.md                  # how to build / apply
└── logs/
    ├── ioreg-wex-backlight-sample.txt         # live ioreg dump (working state)
    └── backlight-chain-analysis.md            # raw diagnostic readings and reasoning
```

---

## Applying the patch

The main patch is a unified diff against **upstream WhateverXe 0.8.7**:

```sh
cd WhateverXe-0.8.7
patch -p1 < ../wex-0.8.7-raptorlake-igpu-backlight.patch
python3 tools/build.py --release
```

It includes the G614JVR eDP repair, the 120 Hz EDID injection, and the backlight fix —
you do not need to apply the other two patches separately (they are kept for reference).
See [docs/applying-the-patch.md](docs/applying-the-patch.md) for the full build setup
(MacKernelSDK + Lilu headers).

---

## Limitations

- Only **60 Hz and 120 Hz** are implemented and verified. Other refresh rates are not.
- The fix is written against the G614JVR panel (EDID vendor `0xA151`, product `0x2021`).
  Other panels may need different EDID timing and PWM parameters.
- The backlight path targets panels whose DPCD lacks the AUX-enable capability bit and
  which are driven by the SoC PWM pin. Panels with working AUX backlight are untouched.
- This is a device-specific patch, not an upstream merge candidate as-is. If the
  behaviour is useful upstream, the maintainers are welcome to reuse the approach.

---

## Credits

- **b00t0x** — [WhateverXe](https://github.com/b00t0x/WhateverXe), the upstream project.
  All underlying driver logic is theirs; this repo only adds board-specific adaptations.
- **WorkBuddy AI** — source analysis, diagnosis, implementation and verification.
- Upstream internal-panel work also draws on
  [WhateverXe-RaptorLakeP](https://github.com/samranahmad09/WhateverXe-RaptorLakeP),
  [X1Carbon-G11](https://github.com/dssoftx/Hackintosh-X1Carbon-G11-IrisXe-Tahoe),
  [XPS13Plus](https://github.com/JulioNectar/Hackintosh-XPS13Plus-IrisXe-Tahoe) and the
  [Linux i915 display sources](https://github.com/torvalds/linux/tree/v6.12/drivers/gpu/drm/i915/display).

## License

BSD-3-Clause, inherited from WhateverXe / WhateverGreen. See [LICENSE](LICENSE).
