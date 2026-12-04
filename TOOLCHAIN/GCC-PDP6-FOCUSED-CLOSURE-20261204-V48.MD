# PDP-6 focused GCC integration closure v48 (2026-12-04)

GCC 05e2bb81, host DAS 363fb58, testkit baacd528 (including the
600/602-second AAP watchdog from a37ae3b7). The private v46 installation
is unchanged. This stage closes the outstanding AAP timeout image
coverage, without starting a new comprehensive compiler sweep.

## Exact replay and equivalent images

The retained v46 matrix had 8761 passing AAP cells and 49 timeout cells.
All 49 exact configurations passed on SIMH in v46. The extended-budget
v47 replay recovered eleven AAP passes. v48 first resumed only the 38
outstanding configurations, recovering seven more, then reduced the
remaining diagnostic work to fifteen distinct executable witnesses.
All fifteen selected witnesses passed. No new timeout or wrong-result
checkpoint was recorded in the v48 runs.

The 49 configurations contain 25 distinct linked executable images.
For each equivalence group, the independent private checker requires
identical registered source identity, machine, ABI, deposit mode,
execution mode, start and entry, linked DXR bytes, complete symbol map,
100000000-instruction budget, and the same expected result word
(__test_exit = 0). Each actual AAP witness also has its original
assembly and linked image checked against its passing SIMH counterpart,
HALT termination, correct result word and valid instruction count.
All 25 distinct images have actual successful AAP execution. Sixteen
other configurations have identical images and execution contracts;
these retain their original per-cell checkpoint status. In particular,
two interrupted duplicate checkpoints still say running, but no replay
process remains active. No PASS checkpoint was manufactured.

| Source family | Direct AAP passes | Equivalent configurations |
| --- | ---: | ---: |
| kcc-libc-memcmp-words-v2 | 1 | 0 |
| 20011008-3 | 8 | 0 |
| 961017-2 | 8 | 0 |
| memcpy-1 | 4 | 4 |
| memcpy-2 | 4 | 4 |
| strcmp-1 | 4 | 4 |
| strncmp-1 | 4 | 4 |
| Total recovered | 33 | 16 |

Combined original matrix coverage: 8794 independently passed AAP
configurations plus 16 exact-image equivalents = 8810 covered,
zero outstanding distinct timeout images. This is not 8810 independent
AAP executions or a fresh complete sweep of the final toolchain.
The largest observed recovered test took 270.37 seconds and executed
51794750 guest instructions. The final 600-second watchdog is retained;
no guest instruction budget or assertion was changed.

## Evidence

HOME/tmp/gcc-pdp6-optional-v46.OdFg85xK retains the v46 matrix and SIMH
controls, aap-resume-v48.log, aap-distinct-v48.log, the final exact replay
checkpoints and the original fifteen-cell representative selection.
The last runner summary refers to those fifteen selected cells only.
The separate checker reconstructs the combined 8810-cell coverage.

| Evidence file | SHA256 |
| --- | --- |
| check-distinct-v48.py | 800265dd113dee43b3f849dccf065b3e7de5807aa3a134259579c2a008a09f35 |
| distinct-evidence-v48.tsv | 8541afc508d34809ae165d3ddc0ff5043d18c24f9a553a24954d5fa7938014cc |
| recovered-aap-v48.tsv | 859906ee12f7d14a74f1097ebb3c1e6cd546c10f11f236217b59c61f2a4b9c51 |
| distinct-selection-v48.tsv | 64b2f2ce2573daafb0e81bc95e5145d53f07f4f89c423c5db4a787d950ef491f |

## Integration policy

At user direction, do not perform a new full PDP-6 GCC/KCC sweep at
the end of this processor stage. Defer the comprehensive regression
sweep until integration of all processors is complete. Focused tests
required by subsequent correctness fixes remain appropriate.
PDP-6 is closed for the current processor-by-processor integration
phase on the bounded evidence in v44-v48. The next processor is KA10;
the retained private prefix selects the already validated KA10/KI10
v6 nominal timing models. GCC's Type 166-specific cost hooks do not
provide KA10 cost integration. The production installation and final
cross-processor regression gate remain deferred; no claim of exhaustive
dynamic reachability, physical hardware verification, or resolution of
the documented raw IDIV emulator discrepancy. No production changes
or push were made.
