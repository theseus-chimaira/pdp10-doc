# DSH function-local inline assembly V334/V335

Private V331 continuation. Target 10240 image words with the 12288
logical VM ceiling in measured maximum-pressure workloads. V333 Q4
immediate parser release did not change combined BRK12341/live53/
VM13312/SP12245. Other V333 quantum variants size-only.

## Bounded SIXBIT arithmetic V334

For n in 0..511, floor(171*n/1024) equals floor(n/6), since
171/1024=1/6+1/3072 and n/3072<1/6. All products fit signed
36-bit and hosted signed 32-bit int. The native GCC constrained
inline sequence is IMULI n,0253 / LSH n,-012; multiply-by-six
uses IMULI n,6. Both are value expressions with read/write register
operands and cc clobber, no memory access. KCC uses signed C
expressions, emitting IMULI/ASH and IMULI respectively. Its classic
asm() accepts only a string, without operand/output constraints.
Do not use it as if it were GCC extended asm.

Existing length bounds: plain counted names/arguments <=64,
variable metadata fields <=127, diagnostic prefix <=32 and
suffix <=64, final chunk <=102, chunk remaining1..17, builtin
name1..8. No general signed MIN or untrusted S6REC length rewrite.
Native test all512 inputs for both expressions, GCC Os/O2 and KCC,
SIMH/AAP six PASS. KCC complete executor translation/assembly
TEXT8774->8542, DATA5 BSS18 unchanged; compile-only, not a fully
linked KCC shell. Minimal Makefile profile remains GCC-only.

| Function | V331 instruction rows | V334 |
| --- | ---: | ---: |
| dsh_pipe_snapshot_v271 | 196 | 181 |
| dsh_builtin_id | 46 | 40 |
| dsh_pipe_put | 34 | 29 |
| dsh_diagnostic | 55 | 51 |
| dsh_pipe_next | 30 | 26 |
| dsh_alias_value_v200 | 10 | 7 |
| dsh_argv_store | 27 | 24 |
| dsh_pipe_record | 14 | 11 |
| dsh_pipe_unpack_v214 | 76 | 73 |

Counts use splitlines in retained instruction-row census; not final
function size with literals/folding. Exact link image10586->10540,
TEXT9500->9461/BSS662->708/reserve446->492/reclaimed1080->1073.
Initial12288 unchanged; net lower reserve +39, not +46, because
receiver shrank7. Combined12 PASS BRK/VM12288/live0/SP12245;
profile56 PASS BRK/VM12288/live0/SP12005, zero heap-invalid or
stack-range diagnostics. Exact independent DXR replay SHA256
d936152ec3bbfb1d554d4bb156680a6aba9fe2dedd347c1b2cbf89b66987cc92.
Image target remaining300 words. New native arithmetic is a
candidate for future compiler bounded-range lowering under existing
Policy, not a justification for changing general signed division.

## Forward BLT V335 (rejected for size)

Function-body copy, small-vector promotion, and downward overlapping
worker chunk copy. GCC asm volatile, early-clobber register outputs,
memory and cc clobbers, zero count bypass. Nonvolatile experiment
with unused output eliminated by optimizer, so not used. KCC raw
asm leaf inserted additional save/restore frame; C retained.
Local instruction rows -3/-7/-1 but actual linked images:
store10549, argv10545, unpack10551, store+argv10542, all10541
vs V33410540. Folding/layout negate local gains. Size-only; no
guest BLT result or performance claim. Keep V334.

No new stack-reserve, resource-limit, kernel or toolchain change.
V334 private candidate, no install/merge. Original V245 two cases
not re-run on V334; combined fixture and profile passed. Full
KCC/standard-111, all allowed recursion, direct DSH swap, DATA
reachability, allocation refusals and intermittent DCS stalls
remain unqualified. Prior V319 DCS improvement not a proof of
resolution. No whole-shell timing measurement.

Research daimos-tools/research/p10super-v334-v335/.
Testkit tests/experiments/daimos-dsh-bounded-s6-20261211-v334.*.
Evidence HOME/tmp/dsh-inline-20261211-v334.Fb1zHK and
HOME/tmp/dsh-inline-blt-20261211-v335.OL3VnC.
