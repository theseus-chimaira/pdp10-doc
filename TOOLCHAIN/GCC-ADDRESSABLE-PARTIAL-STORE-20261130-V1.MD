# GCC addressable aggregate partial stores (v1)

Status: verified and installed, 2026-11-30.

## Root cause and repair

The optimized small-aggregate assignment fixture lost initial
subword stores to an addressable two-word object. In the initial
RTL, the destination was a ZERO_EXTRACT of a word-mode MEM
whose address was ADDRESSOF of a DImode pseudo. In
purge_addressof_1, the recursive walk treated the MEM as a read
and extracted a temporary register. Lifetime analysis then
deleted the unused register update. The aggregate copy itself
was not defective.

Resolve the storage of a differently sized MEM view under a
partial-store extract before replacing its address. In this
case neither read extraction nor full-register store replacement
preserves the lvalue and untouched bits. The new branch in
gcc/function.c retains memory for the insertion, then processes
the extract length and position as ordinary inputs. The existing
ADDRESSOF stack resolution is reused. Other optimizer paths,
aggregate copies and the ABI remain unchanged.

## Verification

- All 43 outstanding B03 failures reproduced before repair.
- Original unchanged runtime-reduce-struct-assign-small.c:
  0/27 before, 27/27 staged and installed.
- GCC-only gcc-addressable-partial-store-v1.c: 11/44 before
  (all O0), 44/44 staged and installed. Includes initialized
  signed/unsigned subwords, compound assignments, calls,
  aggregate copying and preservation of unaffected fields.
- PDP6 base O1 RTL stores 314, 319, 324 remain memory stores
  through address-of expansion and lifetime analysis. Final
  generated code retains the initial source-field writes.
- Existing 1024 guards (988 runtime PASS, 36 compile_only)
  and 168 previous B03 recoveries retain status and identical
  assembly. Baseline identity and source hashes verified.
- Original image increases 13-15 words, new optimized test
  increases 15-17 words; new O0 images unchanged. All 87 BSS
  extents unchanged. No runtime dependency or speed benchmark.

The remaining 16 B03 cells (20010518-2.c) retain byte-identical
assembly and fail. No packed-layout repair claimed here.
Historical queue: 996 cells across 31 sources; 1284 of 2280
resolved. Separate 22 narrow-comparison guard failures remain.

Installed cc1 SHA256:
ac599b054f351ea2b6fb31cde59422456c2a480a9ca93c1676b1221500e0f23d.
Evidence: $HOME/tmp/gcc-partial-store-v1.00cng8g4/.

Testkit manifests:

- PDP10-GCC-PARTIAL-STORE-REPLAY-20261130-v1.tsv
- PDP10-GCC-PARTIAL-STORE-GUARDS-20261130-v1.tsv
- PDP10-GCC-PARTIAL-STORE-B03-GUARDS-20261130-v1.tsv
- PDP10-GCC-RUNTIME-CLASSIFIED-20261130-v15.tsv

No KCC replay, DAIMOS changes, full-matrix sweep or extended-
section execution claim.

## 2026-12-01 retrospective B12 verification

The B12 nested-calls/live-fields failure was an incidental recovery
from this repair, rather than a separate calling-ABI defect. The
unchanged abi2_nested_calls_live_fields.c fixture had 33 historical
optimized failures (got=64 instead of 79) and now passes all 44
admitted cells on both the pre-B10 and installed B10 compiler.
All 44 assemblies match between those two compilers. Source hash
and all 33 original audit report hashes were verified.

The saved compiler chain was recompiled for PDP6 base O2. Earlier
member-array work changes the assembly, but the immediately
pre-partial-store compiler still fails. The immediately
post-partial-store compiler passes and emits the four previously
missing character-field initialization stores. The repaired
assembly remains identical across the subsequent compiler snapshots
for that probe. This supports the original partial-store diagnosis,
not a new B12 code change. Historical optimized image deltas -2..+6
words, BSS unchanged. No separate new backend change.

Evidence: $HOME/tmp/gcc-string-builtins-v1.OOREQSPR/B12-*/.
Testkit: PDP10-GCC-NESTED-LIVE-FIELDS-REPLAY-20261201-v1.tsv;
PDP10-GCC-RUNTIME-CLASSIFIED-20261201-v25.tsv (8 B11 cells remain).
