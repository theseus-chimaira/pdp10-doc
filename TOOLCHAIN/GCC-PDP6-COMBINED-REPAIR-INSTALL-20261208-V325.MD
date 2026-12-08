# GCC PDP-6 consolidated repair and verified installation v325

2026-12-08. Compiler candidate v322; qualification and deployment v325.
The original 121-root bounded dynamic test-first milestone v321 is
complete. Repair all six affected MD roots together.

- Codes 56/57: honor the P/S field of a native constant halfword
  pointer when MEM_OFFSET is absent; preserve the metadata fallback.
- Code 100: emit an eight-bit DPB for the eight-bit field copy,
  preserving its neighboring bit; the natural C regression passes.
- Code 101: do not replace preserving register insertion by a shift.
- Code 147: normalize nested constant sums modulo the 36-bit target
  word before printing; share the length and template selector.
- Code 390: constrain TLZN to the left-half mask domain, right-justify
  the mask in Y, and emit the long-branch label through %l.
- Reconcile the 302 measured conservative default lengths with the
  actual extraction, insertion, nested addition, sign-fill and
  signed-memory output paths. No remaining discrepancy in the matrix.

Six affected matrices: 2914 accepted printer rows, 2788 successful
model runs (230 intended negatives), 27216 positive checks.
All 24 TLZN branch layouts (48 model runs), 406 earlier v301-v303
repair groups (812 model runs), and six natural eight-bit field copy
groups (12 model runs) pass. First build caught an inaccessible
SAME_REG macro in generated attributes; replace it with explicit
register checks. All 36 prior ownership problems resolved: preserve
needed historical script identities under genuine owners, remove
two superseded unreferenced scripts. Final static audit covers 1351
scripts with zero issues.

## Installed-versus-staged quality gate

Use the actual installed compiler and the staged candidate driver,
their selected libgcc archives, the installed libc and host tools,
and both AAP and SIMH. Compare the same 924 natural C configurations
of the original v305 grid. Reconstruct linked images independently.
Retain successful historical outcomes only for identical complete
images/maps and identical model binaries, with original log hashes.
A variable-name collision in the comparison harness affected 80
artifact path joins; retry these and four prior compile failures.
The consolidated report contains all 924 IDs without duplicates.
No candidate failures or lost prior passing cells.

| Outcome | Old installed | Candidate |
|---|---:|---:|
| PASS | 308 | 924 |
| Wrong result on both models | 612 | 0 |
| Compilation ICE | 4 | 0 |

For the 308 common passing cells, root text 184775 -> 190688 words;
linked text 188343 -> 194256; total linked text/data/BSS
2447027 -> 2452940 words (+0.24 percent), data/BSS unchanged;
AAP steps 3405706 -> 3355568 (-1.47 percent).
133 individual images grow and 168 individual step counts grow.
Correctness dominates the small aggregate RAM increase. These
are benchmark populations, not a single program's RAM consumption
or hardware-calibrated latency. Preserve remaining size/speed work.

## Installation

The old installed driver selected base libgcc for PDP-6. The new
driver and specs select distinct base/native166 archives for native71
and raw72. The stage preserves installed unrelated libraries, target
headers and host tools, rather than copying the whole private prefix.
Install only ten hash-bound files: driver, cc1, collect2, tradcpp0,
specs, float.h and four libgcc archives. Back up all replaced files
and record newly created archive paths; use same-directory atomic
replacements and rollback on verification failure.

Installed at /home/theseus/cross. Source commit e18fc827 on
origin/master; testkit qualification commit 13017506 on origin/main.
Compiler SHA256 de3b1fa515fba2cb970c81f70f114146caff54d8be6756fab378f320f58d7403.
Verify actual installed driver/cc1/selected libgcc and exact staged
object identity for base, pdp6, 166, both ABIs (six smoke tests).
Repeat six natural field-copy groups on the actual installed prefix:
all twelve model runs pass. No rollback required. Backup:
$HOME/tmp/gcc-pdp6-combined-repair-v322.iVavlCRt/install-backup-v325.

Manifests in pdp10-testkit:
- PDP6-GCC-COMBINED-REPAIR-20261208-V322.json
  SHA256 7514154c1dc11c09669674123834b8bb74754cddb150de10ee500a7169002e9e.
- PDP6-GCC-INSTALL-CANDIDATE-20261208-V325.json
  SHA256 328a278236ba5a546cb802e238677745be1e5374557663b6cbdb92534a779b38.
- PDP6-GCC-INSTALLED-20261208-V325.json
  SHA256 e65a8ffaffe64936bc9a132e40ecb050bcdd52d384d4d80d94c877f8a07696df.

Remove 4185 redundant comparison-attempt files only after verifying
the retained image/log dependencies. Keep necessary historical
evidence. The new compiler is the installed default for subsequent
work. This is a bounded comparative release, not complete Phase G
qualification. Rebind the remaining semantic/lowering, context,
producer, request/cost and acceptance ledgers to v322; G4 caller
rebuild and G6/G7 reconciliation remain open. No KA10 integration
or new full cross-CPU sweep; hardware calibration excluded.
