# FTLC sevrikon build

Updated 2026-12-31 on Windows 10.

## Source and branch

- Fork: `https://github.com/Minek123/ftlc` (`origin`). Official source: `https://github.com/rysana-os/ftlc` (`upstream`).
- Both remotes were current at commit `7233e2e` (`0.5.10`). Branch `sevrikon` was created from that commit.
- Upstream 0.5.10 adds substantial register allocation and instruction selection work, cache correctness fixes, and optimizer fixes. Its release notes do not replace the Windows, include-separator, exception, or dispatch fixes below.
- Source uses LF line endings. `.gitattributes` enforces LF under `src`; the checkout has `core.autocrlf=false` because FTLC checks hashes of its embedded runtime sources.

## Local fixes carried forward

Applied the existing `C:\bin\CC\FTLC2\minek_all_systems.patch` and `minek_windows.patch` to 0.5.10. All hunks applied cleanly.

- Windows: larger descriptor and range-lock tables, dynamic poll storage for more than 64 entries, finer short waits, console paste handling, and exception-flag handling.
- Cross-platform: virtual dispatch table heuristic and ARM nested-loop unrolling target setting.
- Windows include expansion: collapse repeated forward slashes in relative include names.
- The 0.5.10 release notes do not list fixes for these behaviors. Regression checks below pass with the patches applied.

## Build

`C:\bin\CC\FTLC\build.ps1` builds the compiler from `source` and writes `C:\bin\CC\FTLC\ftlc.exe`. Its bootstrap is `bootstrap\ftlc.exe`, copied from the verified FTLC2 0.5.9 Windows release (`SHA-256 615cca9c5744792ecf2c5fa00f5432965ff235d240d0fbbf1d98393a693185d2`). It builds `mkembed`, `mkimage`, and three compiler stages; stages 2 and 3 must compare byte-for-byte before the final executable is copied.

PowerShell command:

```powershell
& powershell.exe -NoProfile -ExecutionPolicy Bypass -File 'C:\bin\CC\FTLC\build.ps1'
```

The bypass applies only to that process. Build output is saved under `source\build`; the compiler is outside the Git checkout.

## Verification

- Build completed with FTLC 0.5.10 x64 Windows. Stages 2 and 3 were identical.
- Version reports `ftlc 0.5.10 (x64-windows, experimental)`.
- Regression suite passed for limits, 1,024 range locks, 32,768 descriptors, 4,096 streams, 0.1 ms waits, the multi-file macro case, and exceptions. The old 0.5.9 bootstrap failed the expected capacity cases; the patched compiler passed them.
- Repeated include separators, 128-entry poll heap path, clipboard paste mock, and GCC-matched exception output passed.
- Logs: `C:\bin\CC\FTLC\logs\build-transcript.txt`, `regression.txt`, and `checks.txt`.
- `sevrikonDB` was not rebuilt; this work prepares the compiler only.

## Repeat checks

From `C:\bin\CC\FTLC`, run:

```powershell
python .\regression.py
python .\check_windows.py
```
