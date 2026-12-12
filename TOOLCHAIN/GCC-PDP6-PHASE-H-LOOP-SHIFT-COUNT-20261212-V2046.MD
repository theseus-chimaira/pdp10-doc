# GCC PDP-6 Phase H: loop-local variable shift immediates V2046

## Policy

For local Type166 O2, retain simple single-use positive halfword
constant definitions inside call-free loops if the use is a variable
shift value, or a subtraction whose result has a single use as a
variable shift count. Materializing MOVEI directly into the result
avoids keeping an extra invariant accumulator and copying it on each
iteration. Existing loop legality and dependency checks apply.
Ordinary constant SETs with REG_EQUAL can be marked move_insn;
exclude library-call notes and dependencies rather than all move_insn.
The broader V2037 rule interfered with induction reduction, causing
four 2948-tick increases. V2039 preserves other subtraction users,
eliminating those losses. Extending the same policy to Os (V2044)
has no object-level effect.

## Qualification

V2040 and V2041 H1024 each PASS,56 changed only O2. Compared with
V2038, nofold saves102 resident words,1,303,034,315 model ticks and
76 summed peak-stack words. Legacy saves102/1,304,248,255/76.
No absolute regressions. All462 G assemblies match V2038.
Existing V202/V203 physical observer V2043 passes32 profiles,
512 marked intervals and1584 ordered memory requests; all16
candidate objects match H exactly. V373 eight corrected passes and
eight expected control failures reproduced.

O2 rank violations remain132/256,16 ties. Positive nofold rank gap
falls from4,487,305,432 to3,282,580,450 ticks (26.85 percent).
Legacy gap3,284,119,838. O1 zero violations. Os has two relative
size violations, one word each, in Wide Transactions 71-bit base
and pdp6. Os code itself unchanged. Retain V2038 as the closed-size
reference and reconcile the new relative deficits; V1809 phase
policy does not relax absolute gates. Fresh KCC and consolidated
release qualification remain open. No production installation;
V375 unchanged. No fresh parameter-specific physical observation.

Manifest PDP6-GCC-PHASE-H-LOOP-SHIFT-COUNT-20261212-V2046.json
SHA256 436e821a2da0ec3833f457ce79200589569ec05da755212cfa689d9f1ab6f1b0.
