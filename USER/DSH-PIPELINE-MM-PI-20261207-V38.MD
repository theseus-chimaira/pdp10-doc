# DSH pipeline root-I/O failure: MM/PI diagnosis (v38)

This dated report records its own revision and test scope, not the current
DSH status. Current state: DSH.MD. Open implementation work: DAIMOS TODO_USERSPACE.MD.

## Compiler identity and matched shell

The original indexed aggregate-copy reproducer returns 2 on both SIMH
and AAP with the installed GCC, cc1 SHA256
58d7d66b6c749b31f87ebd2453e8f2d4f1c0f4735a30b360d3817fb8d21dd8e0.
The private repaired GCC v260 r4, cc1 SHA256
05c90a3705e0bdbd63c1807b64fb9b0f06f4f0a4e0733fd4345a03333b971009,
passes both. A fresh v37-source minimal chained-overlay build with
v260 verifies both DOVL02 windows and is byte-identical to the v248
v37 reference in both DXR and bundle. No new compiler defect found;
this is not full v260 qualification or installation.

    dsh.dxr SHA256 01239cdb826d035636a1951d024b7fa53c9840664d61ca6d6d11f937c3dab87d
    DSHOVL02 SHA256 52564c27d05d702e6d06289ebf39c66b1bb6620424bace28f5071d69d59f39ba

## Reproduced failure and classification

Private 96K D6FS repacks used the old prebuilt KCC diagnostic kernel,
the accepted installed-host-built DAS V14 pair and the v37 block DXR
with its matching chained bundle. Installed SIMH PDP-6, SHA256
17c73389d9d30ae64baa996fc8c86810f99e7b1cbe72710030e6d5a26a2ac5a3.
An initial packaging attempt omitted the required DAS bundle and
never booted. The corrected repack uses DAS_NATIVE_BUILD to select
the existing matched pair and does not change the original fixture.

Five fresh runs (plain, 8192-entry history, device debug, 262144-entry
history and error-leaf breakpoint) each pass the same seven probes
then fail ECHO MIN-PIPE ! CAT at the root-specific HALT 004545.
No clean shutdown is claimed. The historical monolithic control is
documented in v8; no fresh monolithic v37 run in this stage.

The device trace reports raw Type 270 address 0600243 (octal), READ,
CONI 001105004020, with DRL bit 000020. Global PI disable at simulator
tick 772245879, enable at 772246451, duration 572 simulated units.
Pending DCT service resumes immediately, then PI5 detects DRL and
the driver issues CONO 270,030200 followed by CONO 200,0. This is a
controller error, not watchdog expiry or a rejected DSH RUN block.

The breakpoint at 032742 saves history before error handling and
before the long idle wait that otherwise overwrites the ring. It
shows the preceding long global PI exclusion at 025070 entered
from mm_free (002417), return 002423. The caller at 024226 frees
process slot 5's VM base 0250000. The allocator has 024 octal (20)
extents; mm_find_base scans to index 021 octal (17), and mm_delete
moves the two following descriptors before mach_pi_restore enables
PI at 025073. DCT BLKI service then resumes; PI5 dispatch samples
001105004020 and branches to the error leaf. The earlier global
PI exclusion in proc_exit_current restores PI before cleanup and
is not this long exclusion. These addresses are specific to the
historical fixture, not a new linked kernel.

Final history shows the descriptor event -1, DSK runtime return -5,
failure of the D6FS backing read of logical block 0753 (octal), and
the selected-root comparison 0601 (provider 6, mount 1) before HALT.
The root fail-stop is behaving as designed. This reproduces the
historical pipeline timing class at a different, now proven MM
critical section; it is not evidence that the earlier process-exit
fix was absent. No DSH, MM, controller, timeout or retry policy
change in this diagnostic stage. The current kernel must be rebuilt
and qualified separately; full-GCC boot remains untested here.

## Reproduction and retained evidence

Testkit: tests/validation/daimos-dsh-pipeline-history-20261207-v38.sh
is a SIMH wrapper for the existing minimal-live harness. The optional
history size, device debug and fixture-specific error breakpoint
retain the necessary traces without writing guest registers or memory.
The breakpoint action resumes execution; all failed media are private.

Evidence directories under HOME/tmp:

    dsh-p0-v38.c56uhy (compiler rebuild and invocation logs)
    dsh-gcc-aggregate-v7.dNOlBc (v260 PASS)
    dsh-gcc-aggregate-v7.lL6AmX (installed FAIL)
    edcore-dsh-live-v4-kcc-off.Vn5nIN (plain failure)
    edcore-dsh-live-v4-kcc-off.UBHs4V (instruction history)
    edcore-dsh-live-v4-kcc-off.hvd4up (pipeline-device-v38.log)
    edcore-dsh-live-v4-kcc-off.lahNbU (long final history)
    edcore-dsh-live-v4-kcc-off.ijc1e5 (error breakpoint history)

Kernel fixture: edcore-dsh-live-v3-kcc-off.0uAIfR/build.
KCORE SHA256 03dfc313f1454ea6a6da5b9601abc62c093cd413a4e4160ab587b9ceb5eeb8e9.
DSK MRES SHA256 44e0302a0e85801369e4dc797efe579adf65b0975520c8ff0fdc0a83ecb52c8b.
D6FS MRES SHA256 1355091e7a99321b5ce60ed330ed3e7a7d42af0a9d2e14e4e0c2a72ca5f40eac.
