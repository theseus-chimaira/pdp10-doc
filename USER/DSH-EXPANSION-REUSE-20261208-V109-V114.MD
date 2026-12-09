# DSH immutable operand expansion reuse and direct pinned parser (V109-V114)

Private minimal experiments derived from V108, GCC V322/V325 cc1
de3b1fa515fba2cb970c81f70f114146caff54d8be6756fab378f320f58d7403.
No new handwritten ASM, public ABI, language/resource limits or
1024-word stack reserve changes. Regular DAIMOS build and installed
V104 checkpoint unchanged. Existing V107 source-matched kernel fixtures.
All source and executable experiments belong to daimos-testkit.

## Representation and rejected alternatives

V109 searches existing long (>6 chars) packed ARGV records for exact
value equality. Shared indices refer to immutable owned copies, never
live variable storage. Erase removes payload only at its last reference;
native V87 grow/rebase still updates every index. Eight GCC/KCC SIMH/AAP
native vector tests PASS including moved growth, shared erase, refusal,
24 repeated long arguments and independent logical-value oracle.
Executor4818->4912; linked initial10230->10319 crosses the 10 KW floor.
Do not select V109 alone.

V110 replaces the two private parser call-record dispatch wrappers
with typed lex/parse entries returned by the checksum-verified pinned
parser. Publish after successful bundle close; ordinary function ABI,
not a new wire format. Generic diagnostic API unchanged; private parser
continues using its existing null diagnostic contract. Move interactive
BRK reservation, including all original checks, into INIT APPLY before
environment import. INIT grows420->465 but is overwritten as before.
Parser1477->1446, window1480->1449; resident dispatch192->147;
interactive dispatch102->68. V110 initial10210, both pairs validate.
Real V103 pressure passes; V111 distinct-operand counterexample fails.
Exact source controls reproduced and all four frozen replay hashes match.

V112 checks only the adjacent long value and records extra-reference
count in one additional stack word; native arena prefix offsets unchanged.
Eight native tests PASS. Executor4913, initial10211, no live qualification.
V113 compares identical logical-oracle work (12 rounds, 24 64-char
arguments, append/decode/erase, mock allocation). GCC AAP instructions:

| Workload | V108 native arena | V109 all-value search | V112 adjacent |
|---|---:|---:|---:|
| Identical | 147278 | 157010 | 157142 |
| Different first character | 148862 | 218534 | 158222 |
| Different last character | 150374 | 518126 | 184574 |

All nine native timing executions PASS. Whole-fixture counts include
value construction and oracle, not whole-shell elapsed time. The
original V109/V112 vector tests have unequal reference-checking work;
do not infer operation speed from those counts. Do not select V109,
V110 full value-search or V112 as the next executor.

## Selected V114 private development candidate

Retain V110 direct pinned parser and INIT reservation. Restore the
unmodified V87 native ARGV insertion/erase functions. Only during
ordinary argument expansion, consecutive identical complete IR tokens
(header, packed text and all mask lanes) can reuse an already expanded,
owned immutable record. The original command word is never shared;
it can be erased during alias replacement. Share only non-globbing
operands (test once per equal run); their identical quote masks mean
neither can be erased by glob replacement. Native rebase still adjusts
every index, including shared indices. Commands with a substitution
retain independent original expansion order. No borrowed pointers into
variables, no change to function/SHIFT semantics or wire record formats.
Equal short tokens also benefit; different tokens may produce equal
values without sharing. C-only change, no extra arena field.

Native differential uses actual V100 expansion and extracted V108/V114
argv loop with mock variable lookup, allocator, substitution and
downstream boundary. Six cases: repeated, distinct, unquoted wildcard,
quoted wildcard, substitution, shared records with later moving growth.
Validate values, masks, lookup counts, unique command, erase/rebase
and allocation ownership. GCC/KCC SIMH/AAP old/new 8/8 PASS. Initial
oracle repeatedly scanned wildcards for shared pairs, biasing its
instruction count; corrected fixture tests each operand once for both
variants. Matched whole-fixture AAP GCC592220->549255 (-7.25%),
KCC629265->583022 (-7.35%). Not whole-shell speed proof.
Real focused guest14/14 PASS on V107 GCC kernel: variable mutation
snapshot, SHIFT, alias command and cleanup, mixed quoted/unquoted and
repeated glob, substitution, basic TTY, PS and orderly HALT/CLEAN.
Ordinary PS11264. V114 exact frozen replay normal and STRIP four
hashes PASS; controls from V110 source reproduced.

## Size and real pressure

| Private minimal | V108 | V109 | V110 | V112 | V114 |
|---|---:|---:|---:|---:|---:|
| Executor TEXT | 4818 | 4912 | 4912 | 4913 | 4877 |
| Parser TEXT/window | 1477/1480 | 1477/1480 | 1446/1449 | 1446/1449 | 1446/1449 |
| Initial words | 10230 | 10319 | 10210 | 10211 | 10180 |
| V103 raw BRK peak | 12497 | - | 12208 | - | 12208 |
| V103 rounded peak | 13312 | - | 12288 | - | 12288 |
| V111 raw BRK peak | - | - | 12497 | - | 12497 |
| V111 rounded peak | - | - | 13312 | - | 13312 |

V110 and V114 original pressure: each 9/9 real guest probes, all
64 assignment/alias status witnesses, D6FS CLEAN. Initial rounded
10240, raw12208, heap1968, VM12288, PS12288, absolute SP9959.
V34 no-reload:2357 startup words,25 reads, one interactive lifetime,
zero workers, no invalid markers. Net V108 raw peak -289 and
rounded -1024;80 raw words margin for this workload only.

V111 stronger witness changes A to63 chars and the 23 arguments to
A$A through W$A. The 23 different expanded values are each64 chars.
All other variables/aliases, function, nested SOURCE and limits retained.
V110 and V114 both 9/9 and all64 statuses/CLEAN, raw12497, VM13312,
PS12288, SP9959. Independent V103 checker rejects both:209 raw
words deficit, one rounded page excess. No general12 KW acceptance.
Both repeated and distinct workloads must remain regression tests.
Initial 9 KW floor target would require at least964 further linked
words from V114 (10180->9216), before layout/runtime remeasurement.
This is a proposed architecture target, not proof of achievable saving.
Do not reduce resource/stack limits. Next: distinct wide argv lifetime,
RUN staging, startup-only loader reclamation and executor consolidation.
Full356-probe regression, source integration, native compact KCC,
standard/tape, broader pressure and full-shell timing remain open.

## Reproduction and identities

Testkit experiments:
daimos-dsh-executor-shared-argv-20261208-v109.c/v110.c/v112.c
(versioned full filenames), daimos-dsh-shared-argv-link/test-*v109/v112,
daimos-dsh-parser-entries/dispatch/interactive-dispatch/overlay-stage-
20261208-v110, daimos-dsh-parser-direct-link-20261208-v110.py,
daimos-dsh-argv-timing-20261208-v113.c/.sh,
daimos-dsh-executor-expansion-reuse-20261208-v114.c,
daimos-dsh-expansion-reuse-link/test-20261208-v114,
dsh-v110-replay-20261208 and dsh-v114-replay-20261208.
Validation: daimos-dsh-accept-pressure-distinct-20261208-v111.py,
existing V103 checker and V105 observer. New probes
daimos-dsh-expansion-reuse-20261208-v114.txt.
Focused probe creation initially used nonexistent tests/probes path;
corrected to testkit probes/. No target defect.

V110 normal DXR 634b2499a439185f3dfcf8cd3df06c0dabb2fc9b47eb2b7a7bd9e5ecb744a6db
V110 normal bundle 836b19814fe5a6bf07eb3780d902fc5bfb50472e7eca82a13cd022710100460e
V110 STRIP DXR 22d9311295f9753ed208466f54a17e5e753b7595da4f6eff9877fbe3356f54d6
V110 STRIP bundle bbc4953713b612a5a16b82db0d5cf0f85f2140ebc4a9f8bc5d8f5e7f340ee7cc
V114 normal DXR a8168801bbb981d51106864cdabfd0a55757b7a9d085040fd2237b3808124be3
V114 normal bundle e3193c617d1232342a05b723b0f9fdbc056f5ff5950d1b5ede19d3f87f7a3ba0
V114 STRIP DXR 36199669543ab27f4700746c64b10701af43965272a663836fd2eb7ee265fb5a
V114 STRIP bundle 6d7eab2f37be93298765a9511186b047eab8a1bb7ace7f2bacd132f650dd8c1f

Evidence HOME/tmp/dsh-heap-source-v109.5_qwistq,
dsh-parser-direct-v110.1q2vvmrp,dsh-heap-source-v112.sw8wznes,
dsh-heap-source-v114.nnv3l89_,dsh-shared-argv-test-v109.u8ubfy,
dsh-shared-argv-test-v112.JoRBcY,dsh-argv-timing-v113.7FVmsy,
dsh-expansion-reuse-test-v114.azMYMW (corrected oracle),
dsh-v110-qualification.YPP5Z0,dsh-v114-qualification.dLG845,
edcore-dsh-live-v4-gcc-off.AjDDNT,.Ow8KeS,.3pBvI3,.dL1N2w,.aJ9DGj,
dlink-strip-dsh-v76.jpf4g7gw,.6xh7_y99,.216widl2,
dsh-v110-replay.86le9efu,dsh-v114-replay.cy0o_15x.
No install, commit or push.
