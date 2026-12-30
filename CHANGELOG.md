# Changelog — DVRGA fork

Upstream: https://github.com/nefarius/ViGEmBus (last commit 2023-09-08, effectively unmaintained).
This fork adds buffer-length hardening found in a manual security review (see `SECURITY.md`).

## [1.22.0-dvrga.1] — 2026-12-30

### Security (kernel, user-reachable)
- **VIGEM-01** `Ds4Pdo.cpp` `UsbBulkOrInterruptTransfer`: bounds-check the output-report copy
  (`TransferBufferLength >= DS4_OUTPUT_BUFFER_OFFSET + DS4_OUTPUT_BUFFER_LENGTH`) and the cached
  await-buffer copy; zero-fill the cache; null-check the transfer buffer.
- **VIGEM-02** `Ds4Pdo.cpp` `UsbGetStringDescriptorType`: clamp the LangId copy to the caller's
  buffer length and only write `bLength` when the buffer holds a string descriptor.
- **VIGEM-03** `Ds4Pdo.cpp` `SubmitReportImpl` + `PendingUsbRequestsTimerFunc`: clamp the 64-byte
  report copy to the length the caller granted (no `TransferBufferLength` overwrite before copy).
- **VIGEM-04** `XusbPdo.cpp` `UsbBulkOrInterruptTransfer`: new `XusbCopyInitStage` helper clamps the
  boot-sequence stage copies (3 / 20 bytes) to the caller's buffer size.
- **VIGEM-05** `XusbPdo.cpp` `UsbControlTransfer`: clamp the 4-byte Xenon magic write.
- **VIGEM-06** `XusbPdo.cpp` `SubmitReportImpl`: clamp the 20-byte interrupt packet copy.
- **VIGEM-07/08** `busenum.cpp`: propagate `PdoPrepare` failure correctly and free the `Target`
  on failure / duplicate serial (leaks).

### Notes
- No ABI / IOCTL change; clients are unaffected.
- Remaining follow-up: `UsbSelectInterface` / `SelectConfiguration` pipe-array writes are not clamped
  to `NumberOfPipes` (needs device testing; see SECURITY.md "Residual").

### Verified
- Source-level review only in this environment (WDK build pending; driver signing needs a test host).
- `git diff` shows only `sys/Ds4Pdo.cpp`, `sys/XusbPdo.cpp`, `sys/busenum.cpp`, `SECURITY.md`,
  `CHANGELOG.md`, `README.md`.
