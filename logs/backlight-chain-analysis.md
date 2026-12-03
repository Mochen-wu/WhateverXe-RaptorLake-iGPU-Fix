# Backlight Chain Analysis (raw diagnostic readings)

Recorded on the G614JVR test machine, 2026-12-03, during diagnosis of the iGPU-only
black-panel issue. Values below are the actual readings that led to the fix.

## 1. iGPU-only, before the fix

The EC write worked, but the panel stayed dark:

```
WEXBLCalls          = 32
WEXMBDF             = 93      # EC write succeeded (93%)
WEXMBDFR            = 93      # readback matched
WEXBLBrightness     = 734     # ~1%, explains the faint image
```

SoC PWM chain (stock driver):

```
WEXBLPWMValid       = 0      # SoC PWM not initialised
WEXBLWells          = 3
WEXBLPeriod         = 19200
WEXBLDuty           = 6701
```

Panel eDP DPCD:

```
WEXBLDPCDRev        = 5
WEXBLDPCDCaps       = 155    # 0x9B — bit2 (AUX backlight enable) = 0
WEXBLDPCDCaps2      = 165    # 0xA5
WEXBLDPCDPwmPin     = 1      # panel expects PWM pin
WEXBLDPCDAuxSet     = 1
WEXBLDPCDConnected  = 1
WEXBLDPCDMode       = 8      # 0x721 = 8, PWM-pin mode
WEXBLDPCDEnable     = 0      # 0x720 = 0
WEXBLDPCDBrightness = 0      # 0x722 = 0
```

**Conclusion:** the EC is no longer the control endpoint; the panel waits for a PWM
signal that the SoC never drives, and it cannot be enabled over AUX.

## 2. AUX-only attempt (insufficient)

Writing DPCD `0x721` (mode) and `0x720` (enable) over AUX:

```
WEXBLDPCDFixApplied = 58
WEXBLDPCDFixFails   = 0
WEXBLDPCDFixLevel   = 52316
WEXBLDPCDFixReadback= 52316
```

The writes were ACKed and the brightness register read back correctly — but:

```
WEXBLDPCDMode       = 8      # unchanged
WEXBLDPCDEnable     = 0      # unchanged
```

The TCON acknowledged but never latched the mode/enable change. Combined with the
clear AUX-enable capability bit, AUX backlight cannot work on this panel.

## 3. PWM path — first success, then frozen slider

Driving the SoC PWM pin worked:

```
WEXBLDPCDFixModeRb  = 0      # TCON switched to PWM mode
WEXBLPWMValid       = 1
WEXBLPWMFixDuty     = 17425
WEXBLPWMFixApplied  = 1      # only the first write
WEXBLPWMFixFails    = 16     # all later writes failed
```

The strict target gate (`adlsPanelPWMTarget`) passed only intermittently, so the duty
was stuck at its first value and the slider appeared dead.

## 4. Modeset invalidates cached pointers

Caching the register pointers helped within a session, but a refresh-rate switch
rebuilds the panel/controller and invalidates them:

```
WEXBLPWMFixApplied  = 1
WEXBLPWMFixFails    = 17
WEXBLDuty           = 0
WEXBLDPCDFixModeRb  = 8
```

Fix: re-capture on the new controller right after `LightUpEDP` and replay the last
known brightness.

## 5. Fuse gate — the final blocker

Failure stage diagnostics on the refreshed build:

```
WEXBLPWMFixApplied  = 9
WEXBLPWMFixFails    = 43
WEXBLPWMFixLastFail = 3      # wells/fuse gate
WEXBLFuse           = 0xffffffff8c000000   # bit 0x01000000 clear
```

The same fuse bit was checked in two more places, including the PWM capture routine
that gates `LightUpEDP`. Removing that gate was what finally made cold start and
60 ↔ 120 switching work:

```
WEXBLPWMFixApplied  = 268 → 380
WEXBLPWMFixFails    = 0
WEXBLPWMFixLastFail = 0
WEXBLPWMValid       = 1
WEXBLDPCDFixModeRb  = 0
```

A complete working ioreg dump is in [ioreg-wex-backlight-sample.txt](ioreg-wex-backlight-sample.txt).
