# DSH tape profile: actual startup/parser overlay pair (v8)

The v9 token-lifetime correction resolves the stored-function
regression described below. See DSH-TOKEN-LIFETIME-20261206-V9.MD.
The independent pipeline root-I/O failure remains open.

## Implementation and build

The v7 profile and full-language requirements remain binding. The
experimental native GCC target is:

    make -C userland COMPILER=gcc DSH_PROFILE=minimal dsh-overlay-v8

Use the separately qualified compiler prefix, and a fresh BUILD_ROOT
for each compiler/configuration. The output pair is under
BUILD_ROOT/userland/dsh-overlay-v8: dsh.dxr and DSHOVL02. The latter is
installed as a read-only word file at /SYSTEM/DSHOVL02 in diagnostic
images. Normal boot packaging remains unchanged; do not install
only one member of the pair. Both programs and the bundle are
versioned build artifacts, not writable temporary backing storage.

dsh_overlay_stage_v8.c compiles the existing startup source into
overlay 0 and the existing lexer/parser together into overlay 1.
The original AST and executor remain intact; no second grammar or
interpreter is introduced. Only token-clear was moved into dsh_s6.c
to share it between the resident script feeder and parser. Resident
wrappers preserve existing parser/startup APIs and pass caller-owned
request records. The existing DAS DOVL02 source and packer are reused
directly, without a private loader or modification of accepted DAS.
The packer checks fixed addresses, immutable TEXT, exact extents and
checksums, resident map/manifest replacement and rounded user extent.

The DSH wrapper opens the bundle and temporarily moves the descriptor
above the standard streams if a stream was absent at startup. DSHINIT
returns the resident startup plan before any replacement. Then the
loader replaces the window with the combined parser in physical stream
order. The verified final parser entry is retained after successful
close; the loader context is no longer live. No return into the evicted
startup code or writable overlay state survives. Startup failure is
reported as DSH: OVERLAY and execution does not proceed on invalid
code. The original source-level startup validation remains intact.

The parser is pinned for the entire process lifetime. Its entry calls
do not reopen, seek, or read the bundle. This is intentionally not an
adaptive multi-overlay cache; it preserves the complete descriptor
budget during shell execution, even for pipes. The ordinary startup
sequence needs two payload loads and the existing DOVL02 length check;
the second payload follows the first without a loader seek. A new
DSH process (including a -C/-S child) still loads its own pair. That
cost, plus provider-specific tape movement, must be measured and
reduced before the tape profile can be accepted. No actual I/O trace
or physical tape-motion measurement was made in this stage.

## Size, GCC v236

The private v236 compiler passes the previous indexed aggregate-copy
regression on SIMH and AAP. cc1 SHA256:

    26cab6cc3386134ef470360aab98bd79569fe8d7b669530de10f70b75e3a82cc

The installed GCC remains the older failing compiler; no install or
compiler modification in this stage. Both matched minimal builds use
the same private v236 compiler and installed host DAS/DLINK.

| Minimal profile | Image octal | BSS octal | Initial logical words | Rounded words |
|---|---:|---:|---:|---:|
| Monolithic | 027667 | 002111 | 14352 | 15360 |
| Overlay pair | 023444 | 006722 | 14598 | 15360 |

Both counts include the 1024-word stack and 16-word origin, but not
heap or kernel-side allocations. The overlay increases initial
logical demand by 246 words while reducing initialized image by 2195
words. The reserved window is 2440 words, containing a 2370-word
parser image; 70 words of capacity remain unused. Startup payload
410 words, bundle 2792 words (including 12 metadata words), base
025575 octal. Loader TEXT 370 words, dispatch TEXT 152, dispatch
DATA 4, extra entry pointer one BSS word. The manifest is 12 words.
No rounded allocation reduction has been obtained; 12K remains
2310 initial logical words away before dynamic memory. The next
size work needs genuine shared interpreter/representation savings,
not more mutually evicting overlays or a relaxation of budgets.

## Functional evidence and blockers

- Original compiler regression: v236 SIMH and AAP PASS.
- Monolithic v236 rebuild preserves v7 image/BSS sizes.
- Host minimal startup/input 12 cases, direct lexer/parser and
  resource contract PASS.
- Experimental overlay pair built and verified using the shared
  packer, with unchanged 16K rounded gate.
- Fresh private 96K D6FS image based on the previously accepted KCC
  kernel fixture, accepted DAS V14 pair and GCC-v236 DSH: basic
  erase, TAB separator, IF, FOR, CASE, -C and command substitution
  all PASS. The following pipeline probe HALTs at 004545
  (kcore_critical_device_lost_v1515 + 3). The monolithic v236
  control on identical kernel/artifacts and with the same bundle
  file present reproduces the same seven passes and same HALT.
- The 256K fixture attempt already HALTs at the same routine before
  DSH is started. No successful full 256K qualification.
- A separate 96K overlay run defines F and G, calls each correctly,
  and redefines F successfully. F AGAIN; G prints NEW-AGAIN then
  DSH: NOT FOUND: ECHO. Subsequent ECHO, TRUE and PS lookups fail.
  Orderly HALT is not reached. This reproduces the older function
  failure pattern, but its exact cause is still unclassified.

No new compiler defect has been established. Pipeline and stored
function failures remain blockers. No runtime VM high-water,
successful post-HALT filesystem check, full 115-case conformance
or TSFS/DTFS media acceptance is claimed. No new KCC compilation,
kernel change, production installation or commit.

The common daimos-testkit DCS runner accepts EDCORE_DSH_BUNDLE for
private root repacking; the v7 minimal suite is reused, and the v8
stored-function probe script is kept separately so a pipeline
failure cannot prevent its execution. Evidence under HOME/tmp:

    dsh-overlay-v8.RVz66e
    dsh-gcc-aggregate-v7.ZjfUZj
    edcore-dsh-live-v4-kcc-off.w3xJRK
    edcore-dsh-live-v4-kcc-off.EV5IJH
    edcore-dsh-live-v4-kcc-off.qc2vip
    edcore-dsh-live-v4-kcc-off.j1GklQ

The overlay build is an isolated implementation stage, not the
released tape profile. Resolve the existing failures before enabling
the overlay pair in production boot packaging; next measure real
overlay I/O and reduce the resident executor/data representation
toward 12K and 8K without reducing programming capabilities.
