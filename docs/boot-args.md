# Boot Arguments

## Arguments required by this fix

```
-wex-edp-fix-training -wex-ddi-conflict-select-first -wex-g614-120hz
```

| Argument | Purpose |
|---|---|
| `-wex-edp-fix-training` | Repairs eDP AUX power-well / link training on this panel. |
| `-wex-ddi-conflict-select-first` | Resolves the DDI conflict when both internal eDP and external outputs are present. |
| `-wex-g614-120hz` | Enables the 120 Hz EDID DTD injection (vendor `0xA151`, product `0x2021`). |

**The backlight fix is enabled by default** — no boot argument is needed for it.
This is deliberate: on this machine OpenCore's `Kernel > Boot-Args` cannot override
`boot-args` already present in NVRAM, so diagnostics/backlight features are compiled
in rather than gated behind a flag.

## Full set used on the test machine

For completeness, the test machine's NVRAM `boot-args` at verification time:

```
-itlawdl -itlawdlllw -autopkgbeta amfi=0x80 -allow3d -disablegfxfirmware
nvfb=1 nvaccel=1 nvfbheads=4 -nvkmsnosmooth gfxrst=4 itlwm_he=1
ssvdisable nvrmacpibl=1 -btlfxboardid -ibtcompatbeta
ipc_control_port_options=0 -wex-edp-fix-training
-wex-ddi-conflict-select-first nmxaudio=0 alcverbs=1 nvrmtgp=1
nvrmgps=1 nvrmnvpcf=1 nmxvt=1 nvrtd3=1 nvrmaspm=1
-wex-g614-120hz -btleadv
```

Only the three `-wex-*` entries above relate to this patch. The rest are unrelated
Wi-Fi, NVIDIA and audio settings of the test machine and are not required.
