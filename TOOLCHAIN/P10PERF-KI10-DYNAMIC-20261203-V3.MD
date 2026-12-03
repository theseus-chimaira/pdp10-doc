# p10perf KI10 nominal timing v3 (2026-12-03)

## Scope and assumptions

The installed runner selects `p10perf-ki10-v3.cjs`. Activation remains
`P10PERF_KI_V1=1`, and the analyzer schema is unchanged. The model
uses the calculated nominal instruction timings in DEC AA-H391A-TK
(June 1982), D-5--D-9, for conflict-free ME10/MF10 1 us core.
It retains execution intervals and separate residual instruction-fetch
allowances. These are nominal estimates, not hardware measurements.

## Timing coverage additions

The initial 320-cell compiler sweep exposed 20,388 unpriced instructions,
of which 19,900 were byte instructions. The new byte observer checks
the actual pointer read, P/S fields, increment and rollover, second
effective-address input and result, and observed data read. For indexed
inner pointers it observes the index accumulator at address calculation.
IBP does not interpret the pointer's I/X fields. Ordinary local indexed
byte operands and fast-memory pointers/data are supported; indirect
inner pointers, unsupported byte fields, pointer/data aliasing, and
restarted byte instructions remain unpriced. No extra guest memory
access or per-instruction log is introduced.

Use the D-5 indexing correction (60 ns per indexed operand address
calculation), D-9 fast read correction (235 instead of 610 ns), and
D-5 fast storage correction (-80 ns) for ordinary byte memory-result
phases. Apply corrections to the D-6 ranges, without substituting a
fitted operand-dependent cost. Ordinary indexed BLT adds the final
60 ns index correction once to its startup; the existing transfer
count and memory-class restrictions remain. The broad fetch allowance
is retained for these paths.

For signed DIV and DIVI register-result forms, exact host BigInt
arithmetic checks the 71-bit dividend (the low word's sign is redundant),
divisor, representable nonexceptional quotient and observed quotient
and remainder. Only eligible successful cases receive the D-7 ranges,
including the documented index and fast operand corrections. Other
division paths retain their existing restrictions. This check is not
a replacement for guest execution or an alternative CPU implementation.

Canonical zero-count shifts/rotates follow the zero-iteration left
path in D-9 and receive the D-7 nominal minimum of 1140 ns before
ordinary indexing corrections. Nonzero shift ranges are unchanged.

## Verification

All 80 registered base-family runtime fixtures executed on KI10 with
GCC O0/O2 and KCC noopt/opt. All 320 cells passed both before and after
the change; instruction counts agree.

| Metric | v2 | v3 |
| --- | ---: | ---: |
| Semantic cells passed | 320 | 320 |
| Executed instructions | 624894 | 624894 |
| Priced instructions | 604506 | 624894 |
| Complete timing profiles | 123 | 320 |

Unpriced v2 executions: IBP 9995, DPB 5884, LDB 3693, BLT 288,
ILDB 176, DIV 162, IDPB 152, LSH 34, DIVI 4. The intermediate
byte/BLT candidate left only the 200 DIV/DIVI/LSH executions.
All 320 final v3 profiles have the same model identity. No opcode
execution counts changed. Within that model, interval comparison
establishes improvement for 68/80 GCC pairs and 37/80 KCC pairs;
12 and 43 pairs respectively remain inconclusive, and none establishes
a regression. This is timing-only evidence, not a resident-size audit.

The three KI10 testkit suites passed against the staged runner. The
new v3 suite also passed against the installed runner. Seven new
fixtures check fast pointers, indexed pointers, fast data, indexed
BLT, signed DIV, indexed DIVI, and all six canonical zero shifts.
Older negative controls now use a canonical large shift and pointer/data
alias, both still outside the timing model. Ownership audit: 641 scripts,
zero issues.

## Open semantic issue and next work

The installed pdp10-js LSH implementation incorrectly handles positive
noncanonical EA 0400. `MOVEI 1,1; LSH 1,400` produces zero, whereas
DEC AA-H391A-TK p. 2-40 specifies the sign and low eight count bits,
so this positive count should be zero and AC1 should remain one.
Reproducer: HOME/tmp/p10run-backend-regression-v1.z8gn9sdp/
ki10-perf-unpriced/guest.report.txt. This is an existing emulator
semantic defect, not a timing-model correction. Audit/fix the shift
group before extending noncanonical counts. No emulator source changes
were installed in this task.

The largest remaining timing uncertainty is nonzero shift execution
and residual fetch overlap, followed by operand-dependent multiply.
Use the D-8/D-9 flowcharts and actual workloads to narrow intervals
without guessing midpoint costs. Complete coverage of the sampled
runtime group does not imply exhaustive ISA or adequate discrimination
for all optimization comparisons. Optional stack profiling remains
deferred until all five processor timing milestones are complete.

Evidence directories under HOME/tmp:

    p10perf-ki10-runtime-v3.EhKuFWIc       v2 baseline
    p10perf-ki10-byte-v3.mX68rGWY          intermediate byte/BLT sweep
    p10perf-ki10-final-v3.CkNXpKyj         final v3 sweep and tests
    p10perf-ki10-install-v3.pkHycqo8       previous installation backup

Final KI10 model identity:

    7ed8078a346e78ce8607dc524daf250b7ecb1c43ac08fba2b9573599b834244a

Installed SHA256:

    p10perf-ki10-v3.cjs  1c846c88be14547c1262b9687041e045f4565d2783924044e3f8d5c9f2005ac7
    p10run-js-v1         c5016f90aa7e4321281ad10137ec11f23c7a22d7016bbad546795b1c8f5b3265

The shared runner retains pre-existing CTY/timer worktree changes.
Only the KI10 model selection is changed by this task. Since the
runner participates in both processor model hashes, regenerate both
KI10 and KA10 comparison baselines when using this installation.
