# Diagnostic Properties

The patched kext publishes a set of `WEX*` properties on the IORegistry root.
Read them with:

```sh
ioreg -l -w0 | grep WEX
```

A live dump from a working iGPU-only session is in
[logs/ioreg-wex-backlight-sample.txt](../logs/ioreg-wex-backlight-sample.txt).

## Backlight chain

These describe the two candidate backlight paths that were investigated.

### SoC PWM path (the one used in iGPU-only mode)

| Property | Meaning | Working value |
|---|---|---|
| `WEXBLPWMValid` | Panel PWM config successfully selected | `1` |
| `WEXBLPeriod` | PWM period read from `0xC8254` | `17777` / `19200` |
| `WEXBLDuty` | Current PWM duty read from `0xC8258` | varies with brightness |
| `WEXBLControl` | PWM control from `0xC8250` | `0` |
| `WEXBLPWMFixApplied` | Number of successful PWM duty writes | grows continuously |
| `WEXBLPWMFixFails` | Failed PWM writes | `0` |
| `WEXBLPWMFixLastFail` | Stage of last failure (`0` = none) | `0` |
| `WEXBLPWMFixDuty` | Last duty value written | varies with brightness |

### eDP DPCD / AUX path

| Property | Meaning | Working value |
|---|---|---|
| `WEXBLDPCDRev` / `Caps` | DPCD revision / capability byte | `5` / `0x9B` |
| `WEXBLDPCDCaps2` | Secondary capability byte | `0xA5` |
| `WEXBLDPCDPwmPin` | Panel expects backlight on PWM pin | `1` |
| `WEXBLDPCDAuxSet` | AUX channel configured | `1` |
| `WEXBLDPCDConnected` | eDP sink connected | `1` |
| `WEXBLDPCDMode` | Raw mode byte at `0x721` | `8` at boot |
| `WEXBLDPCDFixModeRb` | Mode byte after our write | `0` when locked to PWM mode |
| `WEXBLDPCDFixLevel` / `Readback` | Brightness level written / read back | equal |

### EC path (hybrid mode control endpoint)

| Property | Meaning |
|---|---|
| `WEXMBDF` | Last value written to EC `MBDF` (0–100%) |
| `WEXMBDFR` | Value read back from EC `MBDF` |
| `WEXBLCalls` | Number of backlight callbacks observed |

In hybrid mode `MBDF` is the effective control endpoint. In iGPU-only mode the
write/readback still succeed but no longer drive the LEDs — the panel listens on the
PWM pin instead.

## How to tell the fix is working

After boot in iGPU-only mode:

- `WEXBLPWMValid = 1`
- `WEXBLPWMFixFails = 0`, `WEXBLPWMFixLastFail = 0`
- `WEXBLPWMFixApplied` **increases** when you move the brightness slider
- `WEXBLPWMFixDuty` changes with brightness
- `WEXBLDPCDFixModeRb = 0` (TCON in PWM mode)

If `WEXBLPWMFixApplied` does not increase when you move the slider, the brightness
event is not reaching the hook — check `WEXBLCalls` and `WEXBLBrightness`.
