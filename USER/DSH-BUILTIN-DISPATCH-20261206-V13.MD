# DSH: shared builtin classification (v13)

This dated report records its own revision and test scope, not the current
DSH status. Current state: DSH.MD. Open implementation work: DAIMOS TODO_USERSPACE.MD.

## Implementation

One builtin name table and ordinal classifier replace the separate
ordinary-dispatch and pipeline-admission name comparison chains in
`dsh_exec.c`. The existing builtin bodies dispatch on the classified
ordinal; the pipeline-child admission decision uses the same result.
All 17 spellings (including SOURCE and its dot spelling) remain
available. Function/assignment precedence, argument expansion,
redirection setup/restore, error statuses and external fallback are
unchanged. No additional heap allocation or overlay transition is
introduced. The existing SIXBIT exact-name comparison is retained.

## Matched GCC v236 build measurements

| Profile | DXR image octal | BSS octal | Initial logical words |
|---|---:|---:|---:|
| v12 minimal monolithic | 027404 | 001054 | 13632 |
| v13 minimal monolithic | 027230 | 001054 | 13524 |
| v12 minimal overlay | 023202 | 005615 | 13855 |
| v13 minimal overlay | 023026 | 005615 | 13747 |
| v13 standard, all interactive features | 031770 | 001075 | 14917 |

All three configurations save 108 image words; BSS is unchanged.
The parser window remains 2400 words and the bundle 2775 words.
Initial rounded overlay extent remains 14336 words. The initial
12K deficit is 1459 words before any dynamic heap requirements.
PS samples 15360 logical words, not maximum VM or physical residency.

## Verification

The new host test checks all 17 recognized spellings and nine
nonmatches including prefix, suffix and trailing space cases. PASS.
Prior sparse-state, compact AST, positional, startup, EDCORE,
history and fixed resource contract tests PASS. Standard GCC link
with history/editor/completion enabled passes the initial size gate.
The overlay packer verifies the matched resident/bundle pair.

The 26-probe real-DCS diagnostic passes SET, UNSET, EXPORT, CD,
UMASK, SHIFT, EXIT, RETURN, ALIAS, UNALIAS, SOURCE/dot, empty-job
BG/FG, JOBS/WAIT, unknown command status, normal external execution,
PS and orderly HALT. D6FS postflight CLEAN. The READ name is checked
by the host classifier; an interactive READ execution test is not
part of this suite. The known root-I/O pipeline failure and complete
job control are not requalified. The guest uses the accepted prebuilt
96K KCC diagnostic kernel, accepted DAS V14 artifacts and GCC v236
DSH, not a newly built KCC shell. No new compiler defect identified;
no full language conformance, high-water or tape-I/O claim.

The DSH open-work list was consolidated from 486 to 108 lines,
separating current defects, RAM/tape acceptance and deferred language
and interactive additions. Central DSH/ED/EX tasks were reconciled
with v9-v13 evidence. The older history atomic-commit design gate
remains an explicit open requirement. Existing frozen language and
capacity limits remain in force.

Tests in daimos-testkit:

    tests/host/daimos-dsh-builtin-dispatch.sh
    tests/validation/daimos-dsh-builtin-live-20261206-v13.sh

Evidence under HOME/tmp:

    dsh-dispatch-v13.q8tfrC
    edcore-dsh-live-v4-kcc-off.O7NLXx

No production installation, kernel change or commit. Next measure
other shared execution paths and compact resident payloads; resolve
pipeline and toolchain acceptance blockers before release.

2026-12-14 test consolidation: The current builtin classification fixture replaces the historical one; SET is now an external utility rather than a shell builtin.
