# Building this fork (kernel driver)

Reference build used by the DVRGA fork, 2026-12-30. Toolchain: Visual Studio 2022 Community
(MSBuild 17.14.19) + Windows Driver Kit 10.0.26100.6584 + sibling DMF build.

## 1. Prerequisites

- VS2022 with "Desktop development with C++" and the WDK VS component
  (`Component.Microsoft.Windows.DriverKit`, `Component.Microsoft.Windows.DriverKit.BuildTools`)
- WDK 10.0.26100.6584 (`winget install Microsoft.WindowsWDK.10.0.26100` — the installer must run
  elevated; `/q` is the only accepted quiet flag, `/ceip` is rejected)
- DMF repo cloned as a sibling of this repo and built first (`Dmf.sln` Release x64).
  `DmfRootPath` must point at that clone; the default (`$(SolutionDir)..\`) expects the DMF
  source under `<root>\DMF\Modules.Library`.

## 2. Commands

```bat
rem DMF first (needs WDK toolset + Spectre off if the Spectre libraries are not installed)
msbuild Dmf.sln -p:Configuration=Release -p:Platform=x64 -p:SpectreMitigation=false -m

rem this driver
msbuild ViGEmBus.sln -p:Configuration=Release -p:Platform=x64 ^
  -p:WindowsTargetPlatformVersion=10.0.26100.0 ^
  -p:DmfRootPath=Z:\Hermes\data\repos\DMF ^
  -p:SpectreMitigation=false -p:SkipPackageVerification=true -m
```

Flags explained:

| Flag | Reason |
|---|---|
| `WindowsTargetPlatformVersion=10.0.26100.0` | the vcxproj targets 19041; WDK 26100 ships only 26100 km headers (`ntifs.h`) |
| `SpectreMitigation=false` | the Spectre-mitigated CRT libraries are an optional VS component (`MSB8040` otherwise) |
| `SkipPackageVerification=true` | the 26100 WDK ships `InfVerif.dll` only for x64/arm64, not x86; the INF-verification task fails without it |
| `DmfRootPath=…` | include/lib resolution to the sibling DMF clone (see above) |

`sys/ViGEmBus.vcxproj` change in this fork: `POOL_ZERO_DOWN_LEVEL_SUPPORT` removed from
`PreprocessorDefinitions`. WDK 26100's `lkmdtel.h` defines it unconditionally, so the project's
own `-D` triggered `C4005` → fatal under the driver toolset's warnings-as-errors.

## 3. Output

```
bin\x64\ViGEmBus.sys   238,080 bytes   PE32+ x64 native
bin\x64\ViGEmBus.inf    3,760 bytes
bin\x64\ViGEmBus.pdb
sdk\lib\release\x64\ViGEmClient.lib
```

The `.sys` is **unsigned** (test signing / a self-signed cert is needed to load it). Built with
the security patches of this fork; no compile error, no warning.

## 4. Loading for a smoke test

```bat
bcdedit /set testsigning on   (reboot)
devcon install bin\x64\ViGEmBus.inf Root\ViGEmBus   rem or pnputil /add-driver ... /install
```

Verify than plug a virtual DS4/X360 controller with a ViGEm client and check that the device
appears; the DVRGA security fixes do not alter the IOCTL ABI.
