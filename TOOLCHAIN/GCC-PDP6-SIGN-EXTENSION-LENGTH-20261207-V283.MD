# PDP-6 GCC sign-extension length and corrected boundary rebind v283

The v281 boundary parser omitted operandless TRNA, producing 88 false
positive *cbranchltu discrepancies. The actual range compare emits two
comparisons, TRNA and a jump. Its four-word length remains unchanged.
The corrected parser counts operandless instructions, skips only known
zero-width %LBPN/%LBPD/%LBPL internal labels and rejects unknown text
and unmatched/nested printer boundaries. The first rebind attempt
rejected these internal labels; the corrected complete repeat passes.
The original evidence remains unchanged.

The sign_extendsi printer either emits nothing (proven prior sign
extension) or two instructions. Its missing length attribute was one.
Set the conservative maximum to two; do not make a history-dependent
exact claim during branch shortening. Final-time peepholes can change
the preceding RTL. The 20 observed late elisions still need review,
including the interaction with single-word skip targets. This change
repairs the underestimated bound, not the general late-elision problem.

Private v283 candidate built from copied v282 build and prefix. The
only new target source change is the sign_extendsi length attribute.
All 24 v279 natural cells remeasured at actual printer boundaries;
12576 calls, identical per-call instructions and alternatives, all
24 complete DOBJ outputs identical to v277. No fresh guest runs;
previous executions apply only within the exact retained object scope.

Corrected v277 baseline: 283 final discrepancies (170 underestimates).
BLT v282 fixes 97 underestimates; v283 fixes 73 sign-extension cases.
The full v283 remeasurement shows 113 remaining discrepancies and zero
underestimates within the observed domain. The 113 comprise 84 late
elisions (codes 205/207/209/211/212), 14 code-30 memory extracts,
6 movdi partial-pair moves, and 9 extv_reg/extv_memsi cases. No global
source or deployment qualification follows from this bounded result.

Registered audit-gcc-pdp6-length-rebind-v283.py in pdp10-testkit.
Existing ownership audit still reports 36 unrelated issues.
Private work HOME/tmp/gcc-pdp6-extension-length-v283.KePb1YxU.
Manifest: PDP6-GCC-LENGTH-REBIND-20261207-V283.json
SHA256 57ee6eb3630f7d019281f6832866a921f423e4ca717a7dedbe92b44850981026.
G2/G5-G7 remain open; v261 last integrated; no install or commit.
