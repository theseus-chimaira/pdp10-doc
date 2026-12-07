# PDP-6 conversion and comparison costs (F8.2, v114)

2026-12-04. F8.2 complete. F8.3 and F9 remain open. Measure resident
archive dependencies separately from repeated call-site costs.

## Eliminate the redundant unsigned DF conversion dependency

The generic __fixunsdfsi used DF subtraction of 2^35 before the signed
cast for the upper unsigned half. Its dependency closure included the
signed conversion, comparison and DF arithmetic members. The existing
signed libgcc1.s magnitude-extraction implementation already recovers
all 36 bits with logical shifts, including the unsigned high bit.
In the defined C unsigned conversion domain (truncated integer in
0..2^36-1), this gives the same result directly, including negative
fractions that truncate to zero. No out-of-domain conversion contract
is introduced. For bare DOBJ only, export both __fixdfsi and
__fixunsdfsi at the same entry; exclude the generic libgcc2 member.
The existing signed body is unchanged. No extra instructions, DATA,
BSS, local storage or subcalls. This is not a new floating ABI.

| Isolated unsigned DF conversion | Previous native | Previous portable | Shared result |
| --- | ---: | ---: | ---: |
| Extracted TEXT words | 216 | 411 | 40 |
| Maximum sampled call-inclusive model ticks | 1266079 | 2896005 | 123180 |

Savings depend on which other helpers the application already needs.
All four normal-built archives retain 65 exported symbols and lose
one member (native71 57->56, raw72 55->54). All unaffected decoded
members compare identically to v110. The signed and unsigned aliases
share exactly one 40-word member, with no imported symbols. Arithmetic
member totals remain 395 native and 903 portable TEXT words.

## Measurement method and scope

New test-gcc-pdp6-conversion-cost-v111.py measures actual installed
archive calls using exact-rational vectors from the qualified conversion
fixtures and directed canonical comparisons. Select each architecture
and integer ABI explicitly. Compare against a control returning the
same physical result words. Retain the v42 nominal correction: add
8471 per control result MOVE, 10240 for POPJ and 6670 for PUSHJ to the
call-control difference. Verify callee-saved registers, SP, exact
physical result, independent DOBJ/DARC/DXR reconstruction, symbol map,
entry and AAP V2 opcode totals. Model SHA256:
33c65aac396d2b00949e34906201e53764a90eca5f1edbf8d2542101bd367593.
18 distinct entry points, 782 matched pairs (1564 executions), before
and again after the unsigned cast improvement. Save per-vector timing,
archive dependency sizes and linked section counts in samples-v111.json.
Sample maxima are not universal latency bounds. No hardware timings.

Nonzero canonical DF comparison uses __cmpdf2, 15 TEXT words, sampled
maximum 40997 ticks including call; DF narrowing uses __truncdfsf2,
23 TEXT words, sampled maximum 108144. Wide casts and nonzero DF
comparison lower to calls before RTL cost evaluation. Keep measured
helper costs in the linked-cost inventory rather than pretending that
all of these calls survive as arithmetic RTL. Existing SF comparison
price model retained. No noncanonical DF comparison promise.

## Inline conversion adapter

New test-gcc-pdp6-inline-float-cost-v113.py measures the actual inline
instruction templates with exact operands and matched control bodies.
225 matched pairs (450 AAP executions); regenerated on final v114.
Subtract the common caller, including PUSHJ/POPJ, and correct for
control-result MOVE instructions. Include dirty narrow upper bits,
zero, integer power boundaries, both SF signs and exponent extrema.
Generated pdp6-inline-float-prices-v113.h matches the sample results.

| Tied-register form | TEXT instructions | Sample max ticks |
| --- | ---: | ---: |
| unsigned QI -> SF | 3 | 19878 |
| unsigned HI -> SF | 3 | 19878 |
| unsigned QI -> DF | 4 | 23629 |
| unsigned HI -> DF | 4 | 23629 |
| SF -> DF | 3 | 13147 |

New pdp10_pdp6_inline_float_ticks_v113 recognizes only these forms
through RTX_COSTS and pdp10_speed_cost_v6. Use existing Type 166 speed
guard, bare D-format, ordinary SET expression. Include a possible
register MOVE for untied inputs. SF widening can include one guarded
full-word core load and the existing address allowance. Reject volatile
or unsupported memory, packed/narrow memory and other conversion
modes; use original fallback. No new size-mode, non-bare or other CPU
policy. No new inline expansion. The whole archive member is a one-time
extraction cost, not a per-call RTL charge. Actual natural consumption
of every eligible form remains for F8.3 source-form review.

## Call-site inventory and final tests

19 independently compiled function forms, two architecture selections,
two integer ABIs, four opt levels: 304 assembled DOBJ inventories,
including caller TEXT/DATA/BSS, relocations, imports and independently
replayed section sizes after archive extraction. Actual helper links
are separately checked by the v111 direct-call suite. Comparing v112
and v114 yields 304/304 identical assemblies and inventories; aggregate
5140 linked words across separate functions, not simultaneous RAM.
No code-size gain from the price adapter alone. Example native71 O2
counts (including surrounding code, return and literal words):

| Form | Caller words | Replayed linked words |
| --- | ---: | ---: |
| unsigned QI/HI -> SF | 5 | 5 |
| unsigned QI/HI -> DF | 6 | 6 |
| SF -> DF, register | 4 | 4 |
| SF -> DF, memory | 5 | 5 |
| SF -> DF, indexed | 6 | 6 |
| DF -> SF, register | 2 | 25 |
| DF -> SF, memory | 6 | 29 |
| DF -> signed/unsigned SI | 2 | 42 |
| DF comparison, register | 5 | 20 |
| DF comparison, literal | 8 | 23 |
| DF comparison, indexed | 11 | 26 |
| DF sign comparison against zero | 2 | 2 |
| SF comparison, register/memory | 4 | 4 |
| SF comparison, literal | 6 | 6 |

Final v114 compiled conversion test v82: 94/94 paired batches,
35762 exact observations; DF pair v81: 80/80 paired batches, 9808
cases. Both integer ABIs, AAP and SIMH. Static multilib v96 expanded
with shared conversion member invariant: 12 driver links, 24 guests,
4 MRES packages, 12 incompatible ABI, 4 unsupported -r and 2 missing
selected archive rejections. All pass. The previous v112 conversion
suite also passed. No blanket later-CPU or full optimization-level
conversion rerun claimed; F9 remains the clean integration gate.

## Evidence

Private stage HOME/tmp/pdp6-task-f82-v111.rHmnhb9G, prefix-v112 and
prefix-v114. Build logs libgcc-v112.log and build-v114.log. Final cc1
SHA256 9e25ce05ae133818d2c077c5118d29b4433e66b1dbd5319d8ee8d05668a49fdf.
Sample and regression logs in the stage parent. Evidence directories
under HOME/tmp:
- gcc-pdp6-conversion-cost-v111.savkqce3 (before)
- gcc-pdp6-conversion-cost-v111.znthyf5z (after)
- gcc-pdp6-inline-float-cost-v113.s4vmla3u (v112)
- gcc-pdp6-inline-float-cost-v113.wzrcf75f (v114)
- gcc-pdp6-int-float-v82.mebm9jee (v112)
- gcc-pdp6-int-float-v82.7xx43l33 (v114)
- gcc-pdp6-df-pairs-v81.obkgjw_h
- gcc-pdp6-static-multilib-v96.ky6ihi56

F8.3 retains composed resident/stack measurements, actual source-form
and hook-use inventory and final cost-policy review. No production
installation, commit or push.

## Erratum (v225)

The historical FADRI 0 conversion is incorrect on Type 166: opcode
0145 is FADRL, reads AC0 and writes AC+1. Old compiled code fails
with nonzero AC0 on both models. See
GCC-PDP6-NARROW-FLOAT-REPAIR-20261206-V225.MD for the corrected
architecture-specific sequence and sampled costs. The original
evidence is retained, not an acceptance of the old conversion.
