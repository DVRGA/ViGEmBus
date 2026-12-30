# ViGEmBus — DVRGA fork

Windows kernel-mode **virtual gamepad bus driver**: emulates Xbox 360 and DualShock 4 controllers at
kernel level so games accept them without any modification (no proxy DLLs, no API hooking).

Active fork of [`nefarius/ViGEmBus`](https://github.com/nefarius/ViGEmBus) — upstream is **archived**
(read-only, last commit `d986e1d`, 2023-09-08). This fork continues the driver: security hardening,
modern WDK build, and maintenance. Licensed **BSD-3-Clause**, see [`LICENSE`](./LICENSE).

| | |
|---|---|
| **Upstream** | `nefarius/ViGEmBus` — archived, no issues/PRs accepted |
| **Fork** | `DVRGA/ViGEmBus` (`master`) |
| **Security** | 8 buffer bugs fixed — [`SECURITY.md`](./SECURITY.md) |
| **Changes** | [`CHANGELOG.md`](./CHANGELOG.md) |
| **Build** | [`BUILD.md`](./BUILD.md) |

## Why this fork

- **Buffer-length hardening of every user-reachable path.** Audit of the IOCTL/URB handlers found
  OOB reads and writes (up to 63 bytes) on caller-sized buffers in `Ds4Pdo` / `XusbPdo` — any local
  user with access to the device could trigger them. Fixed in `741c149`: VIGEM-01..08, no IOCTL or
  ABI change, existing clients are drop-in compatible.
- **Builds on the current toolchain.** VS2022 + WDK 10.0.26100 (upstream needed VS2019 + WDK 2004).
  Verified Release x64 build: `bin\x64\ViGEmBus.sys` (238,080 bytes), zero warnings.
- **Documented.** `SECURITY.md` (findings + residual notes), `BUILD.md` (flags + traps),
  `CHANGELOG.md`, this README.

## Emulated devices

- Microsoft **Xbox 360** Controller (XInput / XUSB), including the Xbox One S init sequence
- Sony **DualShock 4** Controller (HID/DS4 reports, touchpad, lightbar, rumble)

## Supported systems

- **Windows 10 / 11** (x64 build provided; upstream also shipped x86 and ARM64 targets)
- Windows Server may work but is not supported
- The driver is **unsigned** in this fork's build output — enable test signing or sign it with your
  own cert before loading (see `BUILD.md`)

## Use cases

- Map an unsupported input device to a game without modifying the game
- Use any controller with PS4 Remote Play / games that only accept Xbox controllers
- Route input between machines (layer 2 / network input bridges)
- Test or benchmark games with recorded/replayed controller input
- Work around XInput player-slot assignment order

## Repository layout

```
sys\            KMDF bus driver (Driver, Queue, busenum, XusbPdo, Ds4Pdo, EmulationTargetPDO)
sdk\            ViGEmClient user-mode SDK (submodule ViGEm/ViGEmClient)
app\            installer / helper app (setup) sources
drivers\        devcon (device install tool) + license
patches\        dmf.diff — DMF patch applied at build time
SECURITY.md     audit findings + severity + fixes
BUILD.md        exact build commands and flags (WDK 26100)
CHANGELOG.md    fork history
```

## Build (short form)

1. VS2022 with **Desktop development with C++** + WDK component
   (`Component.Microsoft.Windows.DriverKit`, `.BuildTools`)
2. WDK **10.0.26100** (`winget install Microsoft.WindowsWDK.10.0.26100`, elevated; `/q` only)
3. Clone [`microsoft/DMF`](https://github.com/microsoft/DMF) (or `nefarius/DMF`) as a sibling of
   this repo and build `Dmf.sln` Release x64 first
4. Build `ViGEmBus.sln`:

```bat
msbuild ViGEmBus.sln -p:Configuration=Release -p:Platform=x64 ^
  -p:WindowsTargetPlatformVersion=10.0.26100.0 ^
  -p:DmfRootPath=C:\path\to\DMF ^
  -p:SpectreMitigation=false -p:SkipPackageVerification=true -m
```

Why each flag is needed, and the `POOL_ZERO_DOWN_LEVEL_SUPPORT` project fix, are in
[`BUILD.md`](./BUILD.md).

Artifacts: `bin\x64\ViGEmBus.sys`, `bin\x64\ViGEmBus.inf`, `bin\x64\ViGEmBus.pdb`,
`sdk\lib\release\x64\ViGEmClient.lib`.

## Install / test

```bat
bcdedit /set testsigning on            rem for unsigned test builds, then reboot
pnputil /add-driver bin\x64\ViGEmBus.inf /install
```

or `devcon install bin\x64\ViGEmBus.inf Root\ViGEmBus`. Then plug a virtual controller from a
ViGEm client (DS4Windows, x360ce, XOutput, …) and confirm the device enumerates in Device Manager.

## Credits

Original design and code: **Nefarius Software Solutions e.U.** and the ViGEm community.
Spiritual predecessor: ScpVBus. Uses Microsoft's Driver Module Framework (DMF).
Fork maintenance and security review: DVRGA (`DVRGA/ViGEmBus`).

Upstream end-of-life statement: <https://docs.nefarius.at/projects/ViGEm/End-of-Life/>
