# Native KCC v63e, v63g and v63f backend work

Baseline: v63d f961ee7. Accepted combined source: 4f5e0ff.
Intermediate commits: cd4cc26 (v63e), 5e1cf35 (v63g).
All sizes below are static native DXR image plus BSS, in 36-bit words.

| Phase | v63d | v63e | v63g | Combined |
|---|---:|---:|---:|---:|
| KCC | 6268 | 6268 | 6268 | 6268 |
| KCPP | 30466 | 30466 | 30466 | 30466 |
| KPARSE | 65431 | 65431 | 65431 | 65431 |
| KGEN | 76158 | 74364 | 74357 | 74333 |
| KOPT | 26080 | 26861 | 27106 | 27121 |
| Total | 204403 | 203390 | 203628 | 203619 |

KGEN saves 1825 words relative to v63d; the largest phase is
still 8797 words above 65536, even before dynamic memory.

## Contracts

KPCODE8 moves packed scalar loads, stores and register-field extraction
to the final emitter. Record 25 carries eight numeric words. Operations
4, 5 and 6 are load, store and extraction respectively. KGEN retains
allocation, effective addresses and signed normalization. The final
emitter handles memory fragments, wide arithmetic limbs (35 low bits),
raw aggregate limbs (36 bits), byte padding and bit-pointer advancement.
Previous packed operations 1 through 3 are retained.

KPCODE9 adds INIT_BITS_V63G to the initializer record (23). The mode
encodes the initial bit position and preceding byte width; the count
specifies the exact extent. Record 24 also accepts a five-word symbolic
run, retaining the original three-word label-difference form. KOPT
expands both kinds at final output. KGEN retains initializer traversal
and tracks final layout algebraically. Complete preceding zero words
may be emitted as zero-space directives.

A missing packed array element must fill the exact bit extent, rather
than invoke the ordinary byte-array zero filler, which can align away
a live partial word. The targeted regression exposes this error in
v63e and passes with v63g.

v63f moves final unskipped MOVE/DMOVE register self-copy elimination
to CCOUT. The earlier arithmetic identity cleanup remains before
foldtrna: an identity arithmetic instruction can become a skip.
The foldtrna hazard scan uses a separate predecessor variable and
must not overwrite the selected successor. The focused regression
covers both empty and nonempty prefixes and unchanged rejected folds.
No additional KPCODE version is needed for this output-side change.

## Validation

- v63e: 236 PDP-6/KI10 differential pairs, 164 byte-identical,
  72 passing PDP-6 runs, 31 malformed record rejections, two version
  mismatches rejected, eight existing parser rejections. KPCODE bytes
  63284047 -> 60783407; emitted assembly instruction lines
  445612 -> 440332.
- v63g: 136 pairs, 132 byte-identical; four changed outputs belong
  to the packed-array bug fixture (two targets, two modes).
  Both candidate PDP-6 executions pass and the old executions fail
  as expected. Four known parser rejections. Malformed and mixed
  versions rejected. KPCODE bytes 54487432 -> 54467092.
- v63f against v63e: 236/236 assembly identities and 12 passing
  PDP-6 runs; eight pre-existing parser rejections. Direct optimizer
  and output tests also pass on the combined source.
- Combined source also passes the 80-case phase-byte-identity gate.
- All five native DXRs build. No native compiler guest execution or
  peak stack/heap measurements have been made.

Regression sources are in daimos-testkit tests/validation/kcc-packed-v63e,
kcc-init-v63g and kcc-late-v63f. PDP10-testkit phase checks now expect
KPCODE9. Evidence directories under HOME/tmp are
kcc-packed-v63e.eKImwT and kcc-init-v63g.WXlhYO.
The combined staged bootstrap archive is
HOME/tmp/kcc-init-v63g.WXlhYO/local.tar.gz.
The live installed bootstrap is not replaced before native acceptance.

## Remaining hard targets

Do not move register-allocation-dependent jump/skip or peephole code
wholesale. The late pass still has live register and label-reference
dependencies, skip-slot constraints and buffer-boundary dependencies.
An explicit finalized-block contract is needed for a larger transfer.
The semantic static initializer walker still owns KGEN tree/type/symbol
state, local static allocation, and runtime initialization decisions.
Only its output fragmentation has been relocated. Packed bit-offset
aggregate values wider than two words remain unsupported.

Current test location (2026-12-01): `pdp10-testkit/misc/validation/kcc-packed-v63e` (previously `tests/validation/kcc-packed-v63e` in daimos-testkit).
