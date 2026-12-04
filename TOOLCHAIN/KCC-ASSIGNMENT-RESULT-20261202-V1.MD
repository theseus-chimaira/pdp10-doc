# KCC assignment-result register ownership and null constants

## Defects and correction

A simple assignment to a register variable must store the converted
right-hand value while returning an independent expression value.
Previously `gassign()` in `ccgen2.c` allocated the result VREG with
`r_preserve` set to the destination physical register. An enclosing
operation could then overwrite the variable itself. This affected
integer arithmetic, narrowing conversions, and pointer casts. The
simple register-assignment branch now emits MOVE into the destination
and returns the original RHS temporary. No new permanent tables or
stack reservation; the register allocator may choose a spill when
necessary. The compound assignment and increment paths are unchanged.

Separately, `nisnull()` in `cctype.c` examined the type of the result
of `(void *)integer_constant`, not the integral operand. It therefore
failed to recognize the standard `(void *)0` null-pointer constant.
The test now checks the cast operand before folding its value. General
non-null conversions retain their existing representation rules.

## Native failure and acceptance

The DAIMOS native compiler stalled generating CCEVAL.C. The recovered
KIRM/v14 input contained 15646 complete records and a module-end.
Native KGEN stopped producing output at 113920 words (partial KP2).
Standalone native replay reproduced the stall. SIMH history mapped
it to `dropsout()` / `after()` in KGEN: AC10 was changed from a
PCODE word pointer to `331100154667` by the assignment-result cast
while checking `(p = after(p)) == NULL`. The next call received that
byte pointer; the circular buffer comparison repeatedly wrapped to
its first unconditional-skip instruction. Hosted KGEN completed the
same KIR, so a host-only test was insufficient.

The corrected `ccjskp-gen.s` stores the result in AC10 but compares
an independent temporary; no HRLI of the stored pointer. The exact
native KIR replay on the full 256K PDP-6 disk/drum guest, with only
KGEN replaced, returns status zero, writes 212547 words, and has
14646 complete KPCODED records including module-end and one padding
byte. No kernel stack change or edit to dropsout/after was required.

Regression `tests/validation/daimos-kcc-assignment-result-v1.sh`
(daimos-testkit) passes all four optimized/unoptimized PDP-6 and
KA10 executions. The old compiler fails the raw-pointer check (exit
7); the earlier version of the regression also failed the integer
assignment arithmetic check (exit 5). Genuine void-pointer comparisons,
null checks, raw pointer representation and narrowing casts are tested.
All five private bootstrap DXRs pass format validation. Neither the
installed compiler nor its bootstrap files were replaced.

Evidence: HOME/tmp/kcc-assignment-result-v1.pK3qjH;
HOME/tmp/daimos-native-kgen-cceval-replay-v2.hKzDBP/report.md;
HOME/tmp/daimos-kcc-assignment-result-v1.ilGWLj and baseline
HOME/tmp/daimos-kcc-assignment-result-v1.sJDERa.

This accepts the focused defect repair, not full native self-host
acceptance or general peak-memory measurements.

The broader integrated/split phase byte-identity gate also passes,
including 24/24 identifier and 24/24 UCN linkage profiles, 180
constraint diagnostics and 40 translation-limit diagnostics.
