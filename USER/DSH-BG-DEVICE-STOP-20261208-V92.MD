# DSH default BG and externally stopped device reader (V92)

## Scope

Close the two outstanding focused job-control qualification cases from
V42/V50. No production shell/kernel source change, new assembly, ABI,
limits, or size change. V90 initial10622 words, deficit382 to10240.
Use the corrected V91 PDP-6 DCS PI4 GCC/KCC kernels, matched private
V40 SIMH and retained exact V54/V90 DXR+bundle and regular monolithic
V90 GCC/KCC builds. Native test helpers use private GCC v260 r4 and
its libgcc, ordinary libc crt0/syscall veneers. An initial helper link
omitted libgcc (__main unresolved); corrected link uses the matched
archive, no compiler defect and no source workaround.

## Default BG

Real foreground helper BG92 self-stops by process-group event. On CONT
it checks it does not own the terminal, emits a distinct marker and
returns A=21, B=22, C=23. Test requires exact STOPPED listing, actual
RESUMED marker and exact WAIT status, not merely a BG return code.
Create A in slot1, B in slot2, default BG must select B and retain A.
Create another B in slot2, explicitly BG/WAIT A in slot1, create C in
reused lower slot1; default BG must select C despite the older B's
higher slot number. Continue and reap B, BG with no eligible job
returns1, no STOPPED entry remains. No policy change. This proves
newest creation serial rather than highest slot number, preserving
background foreground-group ownership. The original host recency
oracle remains useful for other lookup/error cases.

## Device-blocked external STOP

Native STOP9 parent launches a child in its existing foreground pgrp.
Child only writes CHILD-READ then issues canonical READ_WORDS on FD0;
DCS output is bounded polling, not a blocking event wait. Parent
queries actual PROCINFO SLEEP, sends TSTP to the child PID, consumes
STOPPED WAIT report and verifies STOP. Parent switches terminal
RAW then COOKED, retiring the line extent. Send CONT, consume exact
CONTINUED report and verify SLEEP, not false runnable completion.
Only after CONTINUED-SLEEP marker does TCP harness send READOK plus CR.
Child compares exact S6REC header, word count and SIXBIT payload, returns
27, parent checks EXITED and value27. Shell must return status0,
show no stopped job and execute an independent ECHO. This is external
STOP during the real saved device-read continuation, not a self-stop
or terminal-generated Ctrl-Z. Does not separately qualify the case
where an input event completes during STOP before CONT, other devices,
or full memory/swap pressure. Existing V42 tty recovery is sufficient.

## Evidence

| Shell / kernel | BG | External STOP |
|---|---|---|
| V54 / GCC | PASS | PASS |
| V54 / KCC | PASS | PASS |
| V90 / GCC | PASS | PASS |
| V90 / KCC | PASS | PASS |
| Regular GCC / GCC | PASS | PASS |
| Regular KCC / KCC | PASS | PASS |

12 focused guest sessions, all orderly HALT, D6FS CLEAN; harness checks
DCS statistics with no nonzero stalled/dropped counters. Eight packing
sessions also passed their five basic probes (40/40). Each BG session
exercises four self-stopped helper processes; each device-stop session
one actual child. No production install or commit. Wider standard/tape,
pressure and simultaneous multi-TTY remain separate release gates.

Testkit tests/validation/daimos-dsh-{bg-recency,device-stop}-20261208-v92.c/.py
and daimos-dsh-job-controls-20261208-v92.sh (reproducible helper build,
private repack, separate fresh copies for each case). Wrapper requires
DAIMOS_REPO, PDP10_PREFIX, DSH_GCC; arguments compiler, prebuilt kernel
build, shell DXR, bundle or -, simulator, DCS/GE base ports. Three
consecutive ports used per terminal. No fixture files in production.

Evidence HOME/tmp/dsh-job-v92.ahHHAZ (V90 bg-gcc/bg-kcc/stop-gcc/stop-kcc,
packing logs, production/v54 wrapper logs), dsh-job-controls-v92.4F8qU1
(regular GCC), .L3WkOR (regular KCC), .6h8RhI (V54 GCC), .wZLM9O
(V54 KCC). Original V90 packs edcore-dsh-live-v4-gcc-off.aacDWu,
kcc-off.WkJe10,gcc-off.pkE9Ym,kcc-off.nzL8o8. Kernel/build provenance
DCS-DCT-PRIORITY-20261208-V91.MD. Accepted language unchanged.
