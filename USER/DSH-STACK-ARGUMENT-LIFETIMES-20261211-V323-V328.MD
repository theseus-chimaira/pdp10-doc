# DSH combined depth and argument lifetime experiments V323-V328

Private minimal GCC non-PURE builds on the V317 layout. The simulator
uses the V319 DCS correction. No new handwritten native ASM, kernel,
toolchain, stack-reserve or resource-limit changes.

The V323 extension of the existing V245 pressure test holds 55 long
variables, 8 aliases, two nested SOURCE levels, and calls F with 23
arguments, then G and H. Its functional checks pass but V317 exceeds
the fixed stack upper boundary by124 words. Thirteen heap-invalid
diagnostics and one stack-range diagnostic occur. This invalidates
the earlier claim of sufficient stack space for combined workloads.

V325 reduces the main-owned argv arena312->168, leaving all command
limits intact and falling back to the existing heap. V326 separates
expansion scratch from resident exact-sized vector and borrows native
plain counted command names, using arena240. V327 retains arena312,
borrows names and uses a four-pointer local vector, promotes once
to a full24-pointer heap vector before overflow, including alias and
glob expansion. The owned records survive vector promotion without
relocation. On failure the original vector remains owned; cleanup
frees any promoted vector and all admitted records. The native
counted-name view is length-bounded, not a hosted representation.
EXEC updates the diagnostic name through an output pointer. Existing
PIPE receive validation admits the same plain counted record format.
No new verifier; observer only makes the removed trim symbol optional.

| Variant | Image | Arena | Raw BRK peak | VM peak | SP peak | Heap invalid |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| V317 (V323 workload) | 10592 | 312 | 12341 | 13312 | 12412 | 13 |
| V325 | 10592 | 168 | 12484 | 13312 | 12268 | 0 |
| V326 combined | 10658 | 240 | 12503 | 13312 | 12162 | 0 |
| V327 | 10638 | 312 | 12396 | 13312 | 12244 | 0 |

All four complete the same12 individual probes plus harness acceptance; V317 is not a
memory-safe pass. V327 removes unused dsh_heap_trim (22 linked words)
from this private minimal link only; original reusable library remains.
V327 raw initial12288, BSS610, fixed reserve394, reclaimed1080, and
44-word observed stack margin. V326 command frames39+34 ->15+22;
V32721+22. V326 name-only image10601 (+9 vs V317), size-only.
V328 selects initial stack vectors of4 or24 via a common core but
adds39 image words vs V327 and increases the call frames. Its maximum
25-word saved heap-vector allocation does not justify this static cost;
not run. No general correctness rejection inferred.

V327 both original V245 workloads10 probes each PASS:
BRK12366/VM13312/external78/SP12096. Profile56 probes PASS:
BRK/VM12288/live0/SP11960. No heap-invalid or stack-range diagnostics
in these runs. Additional alias/glob promotion, legacy alias/glob
and current COMMAND suite47/47 probes PASS, BRK/VM12288/live0/SP11867.
The initial legacy V116 suite had45 PASS and2 obsolete expectations
(V140 isolated builtin pipelines and V206 removal of SET). A versioned
test update uses those documented contracts; no source changes needed.
135 individual probes across five accepted V327 runs, excluding the
legacy partial run and harness summary lines. Exact independent
V326/V327 replays match.
V327 SHA256
907433eb81c149a190d061e1d1311fd859fc32cad1e8509a3405f6acfe00cfc7.

Direct swap qualification remains open. V320 parent STATE pressure
witness returned7 (no observed DSH swap); V321/V322 invalid tests
due to accidental SIXBIT shift30->60 when raising loop bound.
V324 corrected the derivation but returned1 before pressure,
so no DSH swap proof. The prior V319 V166 evidence concerns children,
not the shell itself. No new kernel change.

Combined 12KW remains unmet by108 raw words; original V245 now
requires78. V327 is a measured safer experimental candidate, not
a qualified V317 replacement. Fixed stack reserve is not itself a
general overflow guarantee. Full supported recursion including
SOURCE, actual DSH swap, DATA post-init reachability, allocation
refusal, full-profile and release qualification remain open.
No install or merge, V303 production experiment source unchanged.

Research source, input hashes, scripts, TSV and SQLite evidence:
daimos-tools/research/p10super-v323-v328/.
Testkit: tests/experiments/daimos-dsh-combined-depth-20261211-v323.py,
probes/daimos-dsh-argv-promotion-20261211-v327.txt and
probes/daimos-dsh-command-current-20261211-v327.txt.
