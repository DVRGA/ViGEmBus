# Security review — ViGEmBus kernel driver (fork)

Scope: `sys/*` (KMDF bus driver + two PDO targets), commit `d986e1d` (upstream HEAD, 2023-09-08).
Method: manual code review of every user-reachable path: `DMF_IoctlHandler` dispatch (idx table in
`Driver.cpp`), the USB PDO callbacks (`UsbBulkOrInterruptTransfer`, `UsbControlTransfer`,
`UsbGetStringDescriptorType`, `UsbGetConfigurationDescriptorType`, `UsbSelectInterface`,
`SubmitReportImpl`, `PendingUsbRequestsTimerFunc`, `ProcessPendingNotification`) and the child-list
management (`busenum.cpp`, `Driver.cpp`).

Threat model: the device interface is created with the default WDF security descriptor, so **any
local user** can open `\\.\ViGEmBus` (plug / unplug / submit report / request notification) and the
virtual controller's HID collection. Every buffer length that reaches the driver from a caller is
attacker-controlled.

Status: patches applied in this fork. Build/regression status is listed at the bottom (WDK required).

## Findings

| ID | File | Issue | Severity | Fix |
|----|------|-------|----------|-----|
| VIGEM-01 | `sys/Ds4Pdo.cpp` `UsbBulkOrInterruptTransfer` | Copies `DS4_OUTPUT_BUFFER_LENGTH` (5) bytes from `TransferBuffer + 4` without checking `TransferBufferLength >= 9`. A caller that submits a shorter transfer makes the kernel read past the buffer | High (pool read 5 bytes -> info leak via the broadcast `DS4_AWAIT_OUTPUT`, possible BSOD on page boundary) | Zero the destination; copy only when `TransferBufferLength >= OFF+ LEN`; zero/copy the cached await buffer only when the buffer is non-null |
| VIGEM-02 | `sys/Ds4Pdo.cpp` `UsbGetStringDescriptorType` | Index 0 always writes 4 bytes (LangId) and sets `TransferBufferLength = 4` with no size check; indices 1/2 write `bLength` unconditionally (only checked vs the full string length, not vs a minimum 2-byte descriptor) | Medium/High (OOB write up to 4 bytes into a caller-sized URB buffer) | Clamp to `min(length, 4)` and set `TransferBufferLength` to what was copied; only touch the descriptor when `>= sizeof(USB_STRING_DESCRIPTOR)`, else length 0 |
| VIGEM-03 | `sys/Ds4Pdo.cpp` `SubmitReportImpl`, `PendingUsbRequestsTimerFunc` | Sets `TransferBufferLength = DS4_REPORT_SIZE` (0x40) and copies 0x40 bytes into the caller's transfer buffer regardless of the length the caller granted | High (OOB write up to 63 bytes of driver report data -> kernel pool corruption) | Read the original length, `copyLength = min(orig, 0x40)`, set `TransferBufferLength = copyLength`, copy `copyLength` |
| VIGEM-04 | `sys/XusbPdo.cpp` `UsbBulkOrInterruptTransfer` (data pipe, boot sequence) | Init stages write 3 bytes (stages 0-3,5) or `sizeof(XUSB_INTERRUPT_IN_PACKET)` = 20 bytes (stage 4) into the caller's transfer buffer with no length check | High (OOB write up to 20 bytes) | New helper `XusbCopyInitStage` clamps to `TransferBufferLength`, null-safe, sets length to bytes copied |
| VIGEM-05 | `sys/XusbPdo.cpp` `UsbControlTransfer` (case 0x04, Xenon magic) | Copies 4 bytes into `UrbControlTransfer.TransferBuffer` without checking `TransferBufferLength` | Medium (OOB write up to 4 bytes) | Clamp to `min(length, 4)`, null check, update length |
| VIGEM-06 | `sys/XusbPdo.cpp` `SubmitReportImpl` | Writes `sizeof(XUSB_INTERRUPT_IN_PACKET)` (20) bytes and overwrites `TransferBufferLength` without checking the caller's buffer size | High (OOB write up to 19 bytes) | Clamp to the original length before overwriting it; null-safe copy |
| VIGEM-07 | `sys/busenum.cpp` `Bus_PlugInDevice` | On `PdoPrepare` failure the code `goto pluginEnd` without assigning `status`; the stale `STATUS_SUCCESS` is returned and the freshly allocated `Target` leaks | Low/Medium (wrong result, pool leak per failed plug) | Capture `status = Target->PdoPrepare(...)`; on failure `delete Target` |
| VIGEM-08 | `sys/busenum.cpp` `Bus_PlugInDevice` | When the serial already exists (`STATUS_OBJECT_NAME_EXISTS`) the new `Target` allocated above is leaked | Low (pool leak per duplicate plug) | `delete Target` before returning the error |

Everything else checked:

- `DMF_IoctlHandler` validates **minimum** input/output buffer sizes from the table in
  `Driver.cpp` (sizes = `sizeof(VIGEM_* / XUSB_* / DS4_*`) before calling the handlers, so the
  handlers in `sys/Queue.cpp` are safe for the declared sizes. `Bus_Ds4SubmitReportHandler` adds an
  equality check (`InputBufferSize == ds4Submit->Size`), which is strict.
- `Bus_PlugInDevice` / `Bus_UnPlugDevice` validate `Size` and `length` exactly and reject serial 0 on plug.
- `ProcessPendingNotification` (XUSB version) validates the dequeued length is 8 or 3 before use.
- `ReverseByteArray` / `GenerateRandomMacAddress` are bounded by their constants.

## Residual / follow-up (not patched here)

- `UsbSelectInterface` / `SelectConfiguration` unconditionally write `Pipes[0..3]` for interface 0/1
  without checking `pInfo->NumberOfPipes` or the URB size the caller supplied. The USB class driver
  currently allocates enough for the descriptor it received; a hardened variant should clamp the
  pipe array writes to `NumberOfPipes` (needs a real device test to avoid breaking enumeration).
- `Bus_EvtUserNotifyRequestComplete` trusts the `Context` pointer handed by DMF (data broadcast);
  no user input reaches it directly.
- `Util_DumpAsHex` uses `sprintf` (debug builds only).

## Build / verification

- Source patches reviewed by hand. A clean WDK build is required to sign the driver; see `BUILD.md`.
- No runtime harness was used (needs an installed driver on a test machine).

## Reporting

Fork: https://github.com/DVRGA/ViGEmBus · issues/PRs welcome.
