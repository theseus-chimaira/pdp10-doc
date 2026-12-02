# p10perf KA10 dynamic nominal timing v5 (2026-12-03)

## Scope

The installed v5 model extends v4 with canonical zero-count shifts
and rotates. The activation variable, report schema and declared
DEC 1968 unrestricted single 1 us core/fast-AC configuration are
unchanged. The source-derived model identity changes, so regenerate
comparison baselines rather than comparing v4 and v5 elapsed times.

## Zero-count timing

The May 1968 PDP-10 System Reference Manual, DEC-10-HGAA-D,
pp. 2-25--2-26 and 2-31--2-32 gives direction-dependent base times
and 150 ns per shift. The December 1968 KA10 Central Processor
Maintenance Manual, DEC-10-HMAA-D, sections 4.4.1.1--2, p. 4-9,
explains that EA bit 18 selects the direction and that the shift
subroutine proceeds directly from SCT0 to SCT4 when no shift is
required. Thus canonical zero has the nonnegative setup path but
no shift-loop iterations. The nominal derived base times are:

| Instructions | Zero count (ns) |
| --- | ---: |
| ASH, ROT, LSH | 1620 |
| ASHC, ROTC, LSHC | 2000 |

Ordinary EA timing is added separately; indexed LSH with effective
count zero costs 1900 ns in the existing model. Noncanonical counts
outside the supported -255..255 range remain unpriced. These are
manual-derived estimates, not physical measurements.

References:

- https://bitsavers.org/pdf/dec/pdp10/KA10/DEC-10-HGAA-D_PDP-10_System_Reference_Manual_196805.pdf
- https://bitsavers.org/pdf/dec/pdp10/KA10/DEC-10-HMAA_D_KA10_Maint_Dec68.pdf

## Validation

The new testkit regression `tools/test-p10perf-ka10-zero-shift-v1.py`
checks actual PCjs guest output, all six zero-count opcodes,
indexed zero, nonzero direction controls, and a noncanonical
unpriced control. In particular ASHC zero preserves the second
accumulator's original sign. All six KA10 regression suites passed
against the staged runner; the zero-count regression also passed
after installation. Script ownership audit: 640 scripts, zero issues.

All 80 registered runtime fixtures were executed with GCC base
O0/O2 and KCC base noopt/opt on PCjs. Each of the 320 cells passed
its semantic oracle in both sweeps.

| Metric | v4 | v5 |
| --- | ---: | ---: |
| Semantic cells passed | 320 | 320 |
| Executed instructions | 624894 | 624894 |
| Priced instructions | 624860 | 624894 |
| Complete profiles | 310 | 320 |

A private diagnostic replay confirmed all 34 unpriced executions
were LSH with canonical EA zero. They occurred in three fixture
families across ten cells. The new costs were 1900 ns each, a total
of 64600 ns. All other opcode totals and instruction and extra-step
counts agree between the sweeps. The old and new model identities
are intentionally not used for speed comparisons.

Within the v5 sweep, each of the 80 GCC O0/O2 and 80 KCC noopt/opt
matched source pairs had a lower nominal elapsed time in the optimized
configuration. This is timing-only evidence, not a complete
optimization-quality audit of resident size and provenance.

Evidence directories (under HOME/tmp):

    p10perf-ka10-runtime-v5.Zqax4uVi       v4 baseline
    p10perf-ka10-shift-witness-v1.ZaaJRG0g private diagnostic
    p10perf-ka10-zero-v5.aTp9Zrch          v5 candidate and rerun
    p10perf-ka10-install-v5.uBuZugin       previous installation backup

Model identity:

    1b1965f5fd3b5e83373e2a2e82bb148ac695c1ee35539bda431d9b8ecd5c0dfc

Installed SHA256:

    p10perf-ka10-v5.cjs  9ec9a80d2530d0e43caca198ee7d116eb35c9c26926cdee5a47ee110c38f9860
    p10run-js-v1         13e9fb9ef42ef9ddf15e302fd5d8e1ea142f59b7064cdd9737edc63a91e500fa

The installed runner retains pre-existing CTY/timer worktree
changes, as in v4. Only model selection changes in the KA10 commit.

## Readiness

KA10 is ready for the sampled compiler workloads. The sweep does not
establish exhaustive ISA or historical hardware timing coverage.
Unmodeled paths continue to be explicitly unpriced. Continue with
remaining CPU timing work before adding optional guest stack profiling
or diagnostic memory-access statistics; the latter should only take
precedence when necessary to validate CPU timing.
