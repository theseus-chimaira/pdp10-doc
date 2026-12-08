## 2026-12-07: PDP-6 GCC constant loadhi and SUBREG review v264

Frozen v262 r3 candidate unchanged; v261 remains last qualified
compiler. Constant S=1 logical pointer path: 1728 strict cases in
four profiles, all 36 start positions, 888 model runs including 24
negative controls, 5184 positive checks, 2604 request intervals.
Sentinel arithmetic exhausted for all 65536 sixteen-bit values.
Scoped historical revalidation: inspect 924 anchored annotations,
select 88 loadhi-family cells (80 old bitstream footprints), compile
only those. Eight identical, 80 changed / 160 fresh guest runs pass.
Each changed root saves 57..472 TEXT words, DATA/BSS unchanged.
836 excluded cells retain v261 identity; no unconditional full rebind.
Natural SUBREG field regression 16 cells / 32 model runs pass.
Corrected producer trace observes 472 simplifications and 188 hard
register conversions, all lowpart. Synthetic strict 48 cases accept
all intra-word positions via codes 41/50; simplify_subreg maps them
to same hard AC, final MOVE loses high offset. 40 guest cells / 80
model runs confirm 16 wrong-result RTL cells (32 model outcomes).
No natural failing C case yet established. Keep compiler repair
priority: lower non-lowpart SUBREG before hard-register conversion;
investigate producer reachability and destination semantics, not just
MD reordering. No compiler modification, install or commit this turn.
Constant logical pointer review complete in tested domain; candidate
qualification and dependency-scoped rebind remain pending.
86/283 historically closed semantic groups unchanged. Two audits
byte-identical. Manifest: pdp10-testkit/manifests/PDP6-GCC-LOADHI-SUBREG-REVIEW-20261207-V264.json.
SHA256: 51975eadc95774b120f5b8a8870303f2e272390b330223bdfd4d7168944b08d5.
source_complete=false, deployment_ready=false.

### Bounded technical findings

The constant-pointer fixture uses the actual symbolic POINT 1
printer result and an assembler absolute fixture symbol at 030000.
No source instruction is replaced by a hand-written implementation.
The observer checks target core reads, not stack-slot traffic in this
constant matrix. The v263 stack and register-pointer reviews remain
separate. Six word pairs per position cover zero, all ones, differing
adjacent words and alternating/mixed patterns. The sentinel recurrence
is independently exhausted for every possible 16-bit value. Native
indexed and dynamic logical paths remain as in v263.

The scoped corpus selection is an exact old assembly footprint review:
loadhi, zloadhi, sloadhi_1, sloadhi_2, storehi annotations and BPN/BPD
labels, cross-checked against the old LDB stack stream. Source delta
is a single insertion in pdp10_output_maybe_bitptr_hi. The affected
old corpus contains 88 cells, 80 with the old stream. The saved 12704
words summed across these 80 alternative test configurations are not
a single-program RAM saving. No runtime archive rebuild or all-form
timing reclassification has yet been made for the private candidate.
Unselected evidence is not silently rebound.

The natural SUBREG fixture uses explicit shifts, unsigned/signed
narrow casts, and packed field updates with neighbor checks. GDB
Python stop filtering was corrected to check actual RTL modes/code
before reading the RTL union. Only the producer traces were repeated.
The initial strict printer query read which_alternative after operand
cleanup (reset to -1); all strict constraints had succeeded before
cleanup and each selected instruction has one alternative. Reuse
the retained printer output rather than repeating the printer grid.
For SI word 123456,,701234 (octal), HI offset 0 should give 123456,
but gives 701234. QI offsets 0,1,2 should give 123,456,701, but
all give 234. Lowpart controls pass. Tied/disjoint AC cases, both
integer ABIs, and both PDP-6 simulators confirm the synthetic mismatch.
The source audit identifies the same-AC simplification and final
cleanup; bounded natural traces do not prove global nonreachability.
A proper repair needs explicit intra-word extraction/insertion before
any lossy hard-register conversion. No speculative generic fix applied.

The initial diagnostic reports are retained alongside the corrected
ones. All planned matrices completed before consolidation; no
historical guest replay was restarted merely for a harness defect.
Eight manifests and five manual tools registered. Private work:
HOME/tmp/gcc-narrow-v262.PSYAFv9x.
