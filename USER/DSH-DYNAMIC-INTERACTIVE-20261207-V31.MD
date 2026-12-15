# DSH: conditional pinned interactive overlay (v31)

This dated report records its own revision and test scope, not the current
DSH status. Current state: DSH.MD. Open implementation work: DAIMOS TODO_USERSPACE.MD.

## Build and lifetime

Experimental opt-in only: make -C userland dsh-overlay-v8 COMPILER=gcc
DSH_PROFILE=minimal DSH_DYNAMIC_INTERACTIVE=1 BUILD_ROOT=<fresh root>
PDP10_GCC=<matched GCC v248 driver>. Output directory dsh-overlay-v31
contains dsh.dxr, DSHOVL02 (INIT and parser) and DSHINT31 (interactive).
Existing default v8 and ordinary monolithic profiles are retained.
Boot packaging is not switched. DSHINT31 is included only by the private
D6FS diagnostic repack harness. Minimal editor/history/completion are
all off; standard optional history/editor state not yet implemented.

The v30 classification phase runs in INIT before environment import.
Only plan.login or plan.interactive reserves the optional window:
validate manifest base/capacity and check the actual initial BRK equals
its aligned base; then extend BRK exactly once by the verified capacity.
All ordinary allocator blocks subsequently start above that reserved
region. INIT apply uses the same already active image; load/pin parser
and close primary bundle. If required, open the second bundle, verify
its header/record/payload through the existing loader and close; only
then publish its permanent entry pointer. The resident prompt/input/
session wrappers invoke the pinned image without file I/O. RAW entry
remains after successful mandatory loading. Failure exits startup;
no return into an evicted image, no overlay I/O in parser or executor.
Minimal history discard is resident and a no-op. No new kernel code.
A login with redirected stdin still requests session/profile support.
The existing standard profile retains its resident interactive module.

Separate manifests are independently linked and verified in two stages.
The new shared packer option computes the dynamic base from the exact
DXR/BSS/stack/rounded extent, not a guessed address. See
TOOLCHAIN/DAS-OVERLAYS.MD#dynamic-window-and-chained-stream. The optional module is
TEXT-only; immutable, with shared resident input buffer. Capacity 512
words is a provisional conservative choice, payload 426 words, unused
86 words. Both manifests use unchanged DOVL02. The second file contains
434 words (4 header + 4 inline record + 426 payload). Interactive start
adds a separate open/length/record/read/close sequence, and possibly
media positioning; this is not yet a single sequential multi-window
bundle. Script workers skip the entire reservation/load branch.

## Matched GCC v248 build and observation

| Quantity | V30 static | V31 conditional |
|---|---:|---:|
| DXR image octal | 022211 | 021620 |
| BSS octal | 004747 | 004750 |
| Initial logical words (unrounded) | 12928 | 12680 |
| Rounded initial VM | 13312 | 13312 |
| Dynamic interactive reservation | 0 | 512 |
| Parent exact BRK maximum | 13633 | 14145 |
| Parent ordinary heap increment (excluding window) | 321 | 321 |
| Parent logical VM maximum | 14336 | 14336 |
| Parent maximum SP | 12805 | 12805 |
| Worker max ordinary heap (four lifetimes) | 210 | 210 |
| Worker logical VM maximum | 14336 | 14336 |

248 words saved in resident initial image+BSS+stack. Primary parser
window remains 2020, INIT 405, parser 2016, primary bundle 2433.
Dynamic base 032000 octal = 13312. Interactive window end 13824,
ordinary parent BRK peak 14145; same APR page count as v30 in matched
33-probe expansion workload. Four workers have BRK increments 73,
73, 73, 210 words in each run, no 512-word reservation. Stack/BRK
observer no invalid reports; no worst-case or physical RAM proof.
Script initial deficit to unrounded 12K is 392 words; runtime target
remains two pages away for these workloads. The extra interactive
window can increase peak under other loads. No speed claim.

## Verification

All with same GCC v248 shell, accepted prebuilt 96K KCC diagnostic
kernel and DAS V14 artifacts. No new KCC compilation. V31 ordinary
33/33 expansion guest probes PASS. Matched instrumented v30/v31 each
33/33 PASS; same observer executable, isolated media. A dedicated
private D6FS run removes /SYSTEM/DSHINT31 after initial interactive
startup: -C, standalone command substitution, file script, and parent
function/prompt continue. A new interactive child fails with DSH:
OVERLAY and status 2; parent continues. Final 13/13 PASS with no BRK
or stack range violations. The first attempt used unsupported attached
substitution syntax (CAPTURE:$(...)), causing one syntax failure;
corrected to separate argument, no shell change needed. Four final
successful runs: 112 probes total (79 v31, 33 v30), all D6FS CLEAN.
Host startup, AST, expansion and resource regression PASS. Static
control GCC v30-style build with updated packer PASS (same extent).
Packer two matched real links and seven negatives PASS. No compiler
or assembler fault established; pre-existing pipeline PID warning
remains. No actual overlay syscall count, simulated tape motion,
standard optional editor/history or full system GCC acceptance yet.
No install or commit. Keep experimental flag until remaining gates.

Tests in daimos-testkit:

    tests/validation/das-dynamic-window.py
    tests/validation/daimos-dsh-interactive-overlay-live-20261207-v31.sh
    tests/validation/daimos-dsh-expand-live-20261206-v17.sh
    tests/validation/daimos-dsh-vm-observer-20261207-v28.py

Evidence under HOME/tmp:

    dsh-dynamic-window-v31.F7D1Ea (build, observer, static control)
    das-dynamic-window-v31.ku5qi0eo (packer contract)
    edcore-dsh-live-v4-kcc-off.EcG7Ex (v31 33/33)
    edcore-dsh-live-v4-kcc-off.CvtiUT (v30 matched 33/33)
    edcore-dsh-live-v4-kcc-off.hFMaJF (v31 matched 33/33)
    edcore-dsh-live-v4-kcc-off.FpdIL8 (v31 removal/failure 13/13)
    edcore-dsh-live-v4-kcc-off.8ZACE7 (initial syntax-test error)
