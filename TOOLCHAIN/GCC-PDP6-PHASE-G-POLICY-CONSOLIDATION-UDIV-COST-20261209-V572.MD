# PDP-6 GCC Phase G policy consolidation and unsigned-divisor price, V572

## Bounded source inventory and policies

V564 binds the last 13 static template contracts: 956 contexts,
2396 instruction words. V565 binds 1592 distinct assembled dynamic
sequences. The other 12 sequences contain the virtual argument
pointer, not a physical operand. V566 reproduces the actual
eliminate_regs witnesses for 48 contexts (144 final sequences).
All 440 executable static templates and 121 dynamic roots have
bounded policy references. These references preserve conditional
EA, relocation, operand, control and timing admission guards;
unknown exact timing is not zero.

V567 completes the previously interrupted structural consolidation
on installed V531. All 508 original obligations (283 semantic,
121 dynamic, 104 lowering) and 450 static dispositions are present.
The two anonymous scalar IDs are mapped to their unique current
definitions and alternatives, and three stale source-ID gap labels
are reconciled against actual generated codes and definition hashes.
All 8910 dynamic contexts and 144 AP elimination witnesses are
present. Nine omission/staleness controls reject missing and duplicate
obligations, stale definition, missing static path or contract,
missing dynamic context or encoded sequence, missing floating
family and unsupported opcode.

Four narrow integer-to-floating definitions (343,344,347,348)
were qualified separately by V225, outside the original 508-row
queue. V568 reuses the original independent result oracle with
installed V531: 16 profiles, 32 fresh model runs, 10112 checks.
Twelve target objects match V225; four O0 objects differ and
pass the fresh oracle. All 18 V225 price-model source identities
match, including the price header and AAP source. The V225
measured sequence domain remains bounded; no general timing
extrapolation. Complete current MD inventory references comprise
533 candidate definitions, 91 excluded definitions with reasons,
and six metadata definitions: 630 total.

## Cost repair and deployment

The V417 code generation predicate already classifies the physical
36-bit unsigned divisor instead of the host signed CONST_INT.
The V531 cost helper still used the host sign. V569 demonstrates
the actual GCC cost discrepancy: raw positive 2^35 and sign-
extended -2^35 represent the same target word and both reject
the positive DIV lowering, but received 81989 and 66926 ticks
respectively (76 and 62 GCC cost units).

V570 masks the target word in the cost helper and reuses
pdp10_positive_word_divisor_p. Existing cost formulas and timing
samples are unchanged. V569 checks both unsigned division and
remainder, 13 physical boundary values, both host representations
for four high-bit values, eight architecture/ABI/optimization
profiles, and the actual cost-hook admission. 272 cases, 64
expected V531 direct-helper discrepancies; zero V570 discrepancies.
The V7 independent carry and memory-schedule helper test passes
(262144 carry witnesses, 1048576 additional carry checks, 12159
memory schedule cases). These are host cost checks, not new guest
timing measurements.

Independent clean V570 build and V571 compilation of the frozen
1386-cell corpus preserve all target objects relative to V531.
Twelve assembly files differ without object changes. Eleven
generated instruction files and the 44 non-host deployment files
are identical. Only cc1 is replaced in the live prefix; all
47 other deployment files and 13 GCC-related tool identities
remain unchanged. KCC remains outside this GCC identity audit.

Commit db4f7b080241dfd96e2092cfef2bece3116a1eb9 is on remote master.
Installed cc1 SHA256
139993bd09cb7ebc3d8e75fe0160aa39c9792df3280894ae57e3d95e948df6a8.
The 272 post-install cost checks pass; report bytes are identical
to the clean V570 report. V531 backup retained in promotion-v572.

## Acceptance state

V567 is the complete bounded V531 definition-reference index,
not full semantic or timing acceptance. V572 binds the precise
V570 cost-only source change, unchanged generated tables and
target objects, and current cost regression. Do not silently
relabel historical compiler and policy-source identities.
Finish the finite V54 per-context policy applicability review
and G6/G7 acceptance using existing evidence and the source-impact
proof; no new whole PDP-6 guest sweep. Phase G remains open,
and KA10 is not yet started.

Manifest PDP6-GCC-PHASE-G-POLICY-CONSOLIDATION-UDIV-COST-20261209-V572.json
SHA256 e14c16ca7660a7f74e2dce038b1317cec7ff52f73849eaf5bd61d15586a096d4.
Evidence HOME/tmp/gcc-phase-g-final-review-v567.ZZu2808u and
HOME/tmp/gcc-phase-g-udiv-cost-v570.22A8ET7s.
1560 testkit scripts; zero ownership issues.
