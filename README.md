# Ghost Lock — KernelSU Next

[![Release](https://img.shields.io/github/v/release/Vishesh-093/Ghost-Lock-KernelSU-Next?label=release&color=success)](https://github.com/Vishesh-093/Ghost-Lock-KernelSU-Next/releases/tag/GhostLock)
[![KernelSU Next](https://img.shields.io/badge/KernelSU%20Next-3.4.2-blue)](https://github.com/Vishesh-093/Ghost-Lock-KernelSU-Next/releases/tag/GhostLock)
[![Device](https://img.shields.io/badge/device-Galaxy%20S24%20Ultra%20(SM--S928B)-black)](#requirements)
[![Firmware](https://img.shields.io/badge/firmware-S928BXXU5DZDP-lightgrey)](#requirements)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

**One-tap root for the Galaxy S24 Ultra (SM-S928B) — no bootloader unlock, no custom kernel.**

Ghost Lock is a one-tap root bootstrapper for the **Samsung Galaxy S24 Ultra (SM-S928B)** that bundles **KernelSU Next 3.4.2** with a kernel data-exploit payload, so you can gain root without unlocking the bootloader or flashing a custom kernel.

> ⚠️ **Use at your own risk.** This project exploits a kernel vulnerability on a specific, locked-bootloader firmware build. It is intended for research, education, and advanced users who understand the risks of rooting a locked device. Rooting can trip Knox, break Samsung Pay/DRM, and void warranty protections.

## Download

Grab the latest build from the **[Releases](https://github.com/Vishesh-093/Ghost-Lock-KernelSU-Next/releases/tag/GhostLock)** page:

- **`GhostLock-KSUNext-3.4.2-S928B-DZDP.apk`**

## What's inside

| Component | Detail |
|---|---|
| Target device | Galaxy S24 Ultra, model `SM-S928B` |
| Target firmware | `S928BXXU5DZDP` |
| Kernel version | `6.1.145` (`6.1.145-android14-11-33419968-abS928BXXU5DZDP`) |
| Root solution | KernelSU Next `v3.4.2` |
| Exploit | CVE-2026-43499 (kernel data-pointer corruption) |
| Bundled manager | KernelSU Next Manager (installed automatically after root) |

The app embeds the exploit payload, the `ksud` daemon, and the KernelSU Next Manager APK as assets, matched to the exact kernel release string above via a payload table (`targets-v3.json`). If your device/firmware doesn't match a known payload, the app will refuse to run rather than risk bricking it.

## How it works

1. Ghost Lock checks your device model and exact kernel release string against its bundled payload table.
2. If there's a match, it loads the matching exploit (`cve-2026-43499-app.so`) to gain the kernel write primitive needed to patch in KernelSU Next.
3. It installs the matching `ksud` build to enable the KernelSU Next driver, then installs the KernelSU Next Manager app so you can manage root grants and modules as usual.
4. No bootloader unlock, no custom recovery, and the device stays on stock firmware.

## Requirements

- Samsung Galaxy S24 Ultra (`SM-S928B`) on firmware `S928BXXU5DZDP`
- Bootloader locked (stock), OEM unlock **not** required
- "Install unknown apps" enabled for the source you download from

## Installation

1. Download the APK from the Releases page above.
2. Install it on your device (allow installs from your file manager/browser if prompted).
3. Open Ghost Lock and follow the in-app steps.
4. Once rooted, manage su access and modules from the installed KernelSU Next Manager app.

## Compatibility

This build is matched to a single firmware/kernel combination (`S928BXXU5DZDP`). Running it on any other device, model, or firmware version is not supported and the app is expected to decline to proceed.

## Disclaimer

This project is provided for educational and research purposes. The author is not responsible for bricked devices, data loss, voided warranties, or any other consequences of using this tool. Always back up your device before attempting root.

## License

Released under the [MIT License](LICENSE).