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

## History log

### 2026-12-31 - Issues and fixes carried into 0.5.10

This entry records the concrete issue-to-fix mapping for the patch port. The earlier sections remain in place as the original build summary.

- **Windows descriptor exhaustion:** the unpatched 0.5.9 compiler stopped after 2,045 open files. The Windows descriptor table was raised from 2,048 to 32,768 entries; the regression reached 32,765 open files before the expected limit error.
- **Windows stream exhaustion:** the unpatched compiler opened 253 read streams. The runtime stream limit was raised to 4,096; the patched regression opened 4,093 streams with zero incorrect reads.
- **Range lock exhaustion and cleanup cost:** the unpatched compiler failed at lock 65. The lock table was raised from 64 to 1,024 entries and now tracks its high-water mark so cleanup scans only used slots. The patched test passed 200,000 lock changes and the lock-capacity checks.
- **Large `poll` calls:** a fixed stack-only array did not cover 128 descriptors. The Windows poll path now uses stack storage up to 64 entries and heap storage above that. The 128-entry readiness/timeout test passed.
- **Short Windows waits:** a requested 0.1 ms wait measured 10.23 ms on stock 0.5.9 and 1.96 ms with the patch. The patch requests finer Windows timer resolution for short waits.
- **Console paste in noncanonical mode:** key-by-key readers did not receive pasted text from Shift+Insert or Ctrl+V. The Windows console path recognizes both paste keys and supplies clipboard text, converting CRLF to LF. A mocked clipboard test passed.
- **Windows exception flag access:** exception checks used extra address work on each call. The x64 code generator now recognizes the exception flag and uses Windows thread slot 45, matching the runtime. The exception regression output matched GCC after newline normalization.
- **Repeated separators in relative includes:** `#include "db/blob//h.h"` failed despite the header existing. Windows include expansion now collapses repeated forward slashes in relative header names. The reproduced compile-and-run test passed.
- **Sparse virtual dispatch case labels:** eligible `.dispatch` functions could miss a jump table when class numbers were spread apart. The switch heuristic now permits a class-number span up to 512 for those virtual dispatch functions. The existing dispatch fix was carried forward; no separate performance claim was measured here.
- **A64 nested-loop unrolling target:** the target setting omitted A64. The setting now enables nested-loop unrolling for A64 as well as the prior targets. This cross-platform fix was carried forward; it was not exercised by the Windows x64 build.
- **Embedded source hash during the first build:** Git's global `core.autocrlf=true` checked source out with CRLF and `mkimage` rejected the generated library image. The checkout was normalized to LF, local `core.autocrlf=false` was set, and `.gitattributes` now enforces LF under `src`. The rebuild then completed with byte-identical stages 2 and 3.

The fixes and this report were committed as `d0c0ecd7dc693821d85dea263b608558f06c85cd` and pushed to `origin/sevrikon`. No sevrikonDB build was run.
