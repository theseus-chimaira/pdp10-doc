# PDP-6 GCC: bounded instruction-form applicability (V577)

Installed compiler remains V570. V575 and V576 finished the residual
156 dynamic forms without aborting on individual model gaps. All 553
normalized dynamic forms now have retained references (261), new
bounded evidence (285), or explicit conditional timing (7).
V575 checked 672 sequence/object/trace identities, 544 synthetic links
and 631 RH18 sites, with 13177 successful model intervals. V576 executed
all 23 residual forms: 3898 result checks, including 3828 matching
modeled intervals and 70 semantic-only cases. No failing result or
compared price. Synthetic symbol link checks are not guest execution.

The 70 semantic-only cases are 42 DPB cases with variable inner index
and 28 SKIPL/SKIPGE cases at 040000 using separate 16K banks. The V217
single-bank and bounded EA models do not justify exact prices there.
The indexed literal field cost is an estimate with an unknown-index
carry allowance; unsigned compare uses the existing general cost
fallback outside the admitted signed-Boolean model. Do not equate
these compiler heuristics with measured hardware timing.

V577 rechecked the source and retained evidence bindings for all 450
static paths: 440 executable contracts, five retired and five
source-only dispositions. Of 440 contracts, 406 have replay references
and 34 natural observations only. Contract classes: 357 exact template
and constraint, eight narrowed constraint, 62 register-field shared
policy and 13 static-tail shared policy. All 583 opcode references and
3996 shared-policy encoded instruction instances pass the applicability
review. Four ADJBP local loops retain an expression heuristic, not an
exact whole-loop timing claim. Natural-only references reuse the V531
natural ledger, with no new guest or timing runs. Historical model
admission and operand scope remain unchanged.

This completes the enumerated dynamic form review and static contract
binding review, not exhaustive static semantic acceptance or the full
V54/G5-G7 release gate. No compiler repair or release promotion.

Evidence: pdp10-testkit/manifests/PDP6-GCC-PHASE-G-REMAINING-POLICY-20261209-V575.json,
PDP6-GCC-PHASE-G-TAIL-POLICY-20261209-V576.json and
PDP6-GCC-PHASE-G-STATIC-APPLICABILITY-20261209-V577.json.
