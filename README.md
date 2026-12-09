# TempRoot_SamsungM05

Temporary RAM-only KernelSU root fix for the **Samsung Galaxy M05 (`SM-M055F`)** (and compatible Samsung MediaTek `6.6.82` devices such as Galaxy A05 / A06) with a **locked bootloader**, using **DirtyFrag / DFRoot (CVE-2026-43284)**.

## Tested Environment
- **Device:** Samsung Galaxy M05 (`SM-M055F` / MediaTek Helio G85)
- **OS / Firmware:** Android 16 / One UI 8.0 (`BP2A.250605.031.A3.M055FXXS9CZH5`, Sep 2026 security patch)
- **Kernel:** `6.6.82-android15-8-abM055FXXS9CZH5-4k`
- **Status:** Working (`KernelSU [Jailbreak mode]` LKM, SELinux Enforcing)

## The Bug
On `SM-M055F` running Samsung's MediaTek `6.6.82-android15-8` kernel, `DFRoot` succeeds and loads `kernelsu.ko` (`selinux=u:r:ksu:s0`), but `diabl0w`'s stock `samsung-v2.2` `ksud` triggers a kernel panic ~60ms later due to mismatched `CONFIG_SHADOW_CALL_STACK` (`SCS`), `CONFIG_CFI_CLANG` (`CFI`), and Samsung RKP/DEFEX/KDP checks.

## What I Changed to Fix It
1. **Rebuilt `android15-6.6_kernelsu.ko` on Arch Linux** with `CONFIG_CFI_CLANG=n` (`CFI=n`), `CONFIG_SHADOW_CALL_STACK=n` (`SCS=n`), and Samsung KDP/DEFEX/RKP flags matched to the `6.6.82` MediaTek kernel.
2. **Embedded the patched module into `ksud`** by placing `android15-6.6_kernelsu.ko` into `userspace/ksud/bin/aarch64/` in a fork of `diabl0w/KernelSU`.
3. **Compiled a custom `aarch64-linux-android` `ksud` binary** (Android NDK `r29`, API level 26, Rust `--release`) so DirtyFrag can load the patched module cleanly without panicking.

## Installation & Usage

> **Warning:** This is **temporary RAM-only root** for locked bootloaders. **Never** flash `boot`, `init_boot`, `vbmeta`, or mount `/system` read-write. A normal hardware reboot clears root cleanly; just re-run DirtyFrag to re-root.

1. **Install Samsung KernelSU Manager (`samsung-v2.2`):**
   Download and install `diabl0w`'s Samsung KernelSU Manager from [diabl0w/KernelSU Releases](https://github.com/diabl0w/KernelSU/releases).
2. **Install the DirtyFrag Fork (with Custom `ksud` Selection):**
   You **must** use the DirtyFrag fork that includes the **Choose custom ksud** option (stock DFRoot will not let you load a custom `ksud` binary):
   - Download it from **[this repo's Releases tab](../../releases)** *(or from the fork repo: `<PASTE_DIRTYFRAG_FORK_LINK>`)* and install the APK.
3. **Download the custom `ksud` binary:**
   Go to the **[Releases](../../releases)** tab of this repository and download `ksud` from the latest release.
4. **Configure and run DirtyFrag:**
   - Open the **DirtyFrag** fork app → **Settings**.
   - Under **Root Manager**, tap **Choose custom ksud** and select the `ksud` file you downloaded from this repo's Releases.
   - Under **DirtyFrag Helper Module**, leave it on **Automatic (`dirtyfrag-android15-6.6.ko`)**.
   - Make sure **Auto Soft Reboot** is **disabled**.
   - Turn on **Airplane Mode**.
   - Go to **Home**, tap launch, and wait 10–15 seconds without touching the screen.
5. **Verify Root:**
   Open **KernelSU Manager** — it should display **Working [Jailbreak mode]** (`LKM`, SELinux Enforcing). You can turn Airplane Mode off afterward.

## Credits
- **[diabl0w](https://github.com/diabl0w)** — Creator of DFRoot (DirtyFrag) and the Samsung KernelSU (`samsung-v2.2`) fork.
- **MattTheTekie** — For backing me up and helping in DFRoot Discussion #69.
- **Gemini** — For assisting with kernel panic troubleshooting, build flags, and GitHub Actions setup.
