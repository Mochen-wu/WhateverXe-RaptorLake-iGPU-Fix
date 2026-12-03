# Applying the Patch

## Prerequisites

- macOS with Xcode command-line tools
- Python 3.9+
- [MacKernelSDK](https://github.com/acidanthera/MacKernelSDK)
- Lilu 1.7.2 development headers/library

Place `MacKernelSDK/` and `Lilu.kext/` in the repository root, or pass `--sdk` and
`--lilu` to the build script. Upstream source: `b00t0x/WhateverXe` tag 0.8.7.

## Apply

```sh
# Fetch upstream 0.8.7 first
git clone --branch 0.8.7 https://github.com/b00t0x/WhateverXe.git WhateverXe-0.8.7
cd WhateverXe-0.8.7

# Apply the full patch (eDP bring-up + 120 Hz + backlight fix)
patch -p1 < ../wex-0.8.7-raptorlake-igpu-backlight.patch

# Build release kext
python3 tools/build.py --release
```

The main patch is a unified diff against upstream 0.8.7 and includes every change.
`wex-0.8.7-g614jvr-120hz.patch` is the standalone 120 Hz EDID injection, kept for
reference only — do not apply it on top of the full patch.

## Install

1. Replace `WhateverXe.kext` in `EFI/OC/Kexts/` with the built release kext.
2. Keep Lilu loaded before WhateverXe.
3. Add the three `-wex-*` boot arguments (see [boot-args.md](boot-args.md)).
4. Reboot. No NVRAM reset is needed.

The patch is compiled with the backlight fix enabled by default; there is no flag to
turn it on. This is intentional given the NVRAM boot-args override behaviour described
in [boot-args.md](boot-args.md).

## Verify

```sh
ioreg -l -w0 | grep WEX
system_profiler SPDisplaysDataType | grep -E "Resolution|UI Looks like"
```

Then check the values in [diagnostics.md](diagnostics.md), move the brightness slider,
and switch between 60 Hz and 120 Hz a couple of times to confirm the backlight survives
modeset.

## Reverting

Keep your previous `WhateverXe.kext` before replacing it. Reverting is just putting the
old kext back and rebooting — no other configuration change is required.
