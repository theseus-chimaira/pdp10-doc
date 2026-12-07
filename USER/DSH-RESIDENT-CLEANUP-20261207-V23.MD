# DSH: shared cleanup and matched VM high-water observation (v23)

## Resident implementation

Builtin descriptor setup uses the same restore helper for both
normal completion and partial setup failure. Background group and
pipeline publication share job allocation, slot notification, full-table
diagnostic and cancellation/reaping. The cancellation helper is also
used by partial pipeline launch and source-emission failure paths.
An empty expanded argument vector must not return success to a
launch-only caller without publishing a child PID. It now returns 126
in that case; ordinary empty execution retains its previous status.
The host compiler still warns about a possible uninitialized pipeline
PID; no compiler defect is established, and the warning is not
suppressed. Full pipeline/root-I/O qualification remains open.

Private experiments with packed builtin classification and wordwise
name comparison did not deliver a net size improvement; both changes
were reverted. Their intermediate candidate and original source are
retained in the evidence directory. No new parser representation,
bytecode interpreter, limit change, allocation or overlay transition.

## Matched GCC v248 build measurements

| Profile | DXR image octal | BSS octal | Initial logical words |
|---|---:|---:|---:|
| v22 minimal monolithic | 025216 | 001002 | 12448 |
| v23 minimal monolithic | 025207 | 001002 | 12441 |
| v22 minimal overlay | 021422 | 005113 | 12653 |
| v23 minimal overlay | 021413 | 005113 | 12646 |
| v22 standard, all features | 027757 | 001023 | 13842 |
| v23 standard, all features | 027750 | 001023 | 13835 |

Seven image words saved in each profile. BSS unchanged. Parser 2120,
startup 380, window 2120 and bundle 2512 unchanged. No parser window
headroom. The shared packer verifies the final pair. Initial overlay
extent remains 13312 words. Initial deficit to 12K: 358 words.

## Matched high-water experiment

The new test-only observer extends the v11 observer to recognize
multiple matched resident manifest addresses and identities in one
private SIMH executable. The production simulator source and binaries
are unchanged. Addresses are read from the exact resident and kernel
maps; the observer reads emulated memory/registers at user instruction
boundaries. It logs every new logical VM and stack maximum, and worker
exit summaries. It does not impose a new memory limit. Both runs use
identical 33-probe expansion workloads, the accepted prebuilt 96K KCC
kernel and DAS V14 artifacts, private GCC v248 DSH and the same observer
binary. Only the DSH/bundle pair and isolated media/ports differ.

| Observed quantity | v22 | v23 |
|---|---:|---:|
| Parent initial VM | 13312 | 13312 |
| Parent PS VM sample | 14336 | 14336 |
| Parent maximum observed VM | 15360 | 15360 |
| Parent initial SP | 12319 | 12319 |
| Parent maximum observed SP | 12767 | 12767 |
| Worker maximum observed VM | 14336 | 14336 |
| Largest observed worker SP | 12790 | 12790 |
| Stack range violations | 0 | 0 |

The initial stack area begins at 12288 (initial extent minus the fixed
1024-word reserve). The parent high SP is 479 words above this boundary;
the largest observed worker SP is 502 words above it. These are sampled
SP positions, not a proof of maximum stack use for every valid script.
No stack reservation change. Four child DSH lifetimes are recorded per
run. The parent stops with the orderly system HALT, not a process-exit
summary; all rising maximum records are retained through HALT. The
observer also logs an experimental owner-extent sum for exiting workers.
It is not a validated physical residency metric (e.g. transient kernel
allocations and mapping changes); no physical-residency claim is made.

The 14K PS reading understates the observed peak by one APR page.
Both versions reach 15K, so the 12K runtime target remains at least
three 1024-word pages away for this workload. No whole-language worst
case, tape timing or performance claim. The 8K target remains open.

## Verification

Host group publication/rollback fixture checks all four job slots,
full table and failed job allocation (TERM and all expected WAITs),
normal two-descriptor setup/restore and each of its four failure points.
PASS. Existing expansion, grammar, builtin, sparse-state, compact AST,
RUN and fixed-limit host tests PASS; standard GCC link PASS.
Both matched instrumented DCS runs pass 33/33 expansion and nested
SOURCE probes; v23 also passes 10/10 uninstrumented background-group
probes. All orderly HALT, D6FS CLEAN. No new compiler or assembler fault
identified. Empty launch argv guard verified by code review; no direct
malformed-node guest probe in this stage. Full pipeline, job control,
full-GCC boot, frozen conformance, peak RAM and DTFS/TSFS acceptance
remain open. No installation, kernel change or commit.

Tests in daimos-testkit:

    tests/host/daimos-dsh-cleanup-20261207-v23.sh
    tests/validation/daimos-dsh-vm-observer-20261207-v23.py
    tests/validation/daimos-dsh-expand-live-20261206-v17.sh
    tests/validation/daimos-dsh-grammar-live-20261206-v15.sh background

Evidence under HOME/tmp:

    dsh-resident-v23.wDVTzo (candidate, private observer, pair table)
    edcore-dsh-live-v4-kcc-off.00PI34 (v22 instrumented)
    edcore-dsh-live-v4-kcc-off.2NR1CP (v23 instrumented)
    edcore-dsh-live-v4-kcc-off.xyeYcl (v23 background)

Next: prioritize substantial resident/heap reduction and compact
executable representation. Reuse the matched observer for subsequent
workload comparisons and qualify worst-case stack and physical RAM.
The initial image deficit is not the runtime deficit.
