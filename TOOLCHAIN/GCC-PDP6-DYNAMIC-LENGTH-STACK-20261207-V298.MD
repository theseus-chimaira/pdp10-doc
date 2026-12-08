# PDP-6 GCC dynamic length and stack-address evidence v298

The private v287 compiler is unchanged. Replay five strict repair
matrices from v282-v287 in 24 profiles: BLT setup 108, extension
elision 672, signed extraction 600, doubleword move 816, memory
extraction 568. All 2764 observations match their historical
recognition, length, elision and output witnesses; all 16 rejected
cases remain rejected. Bind the repair manifests and report hashes.
Join thirteen additional original dynamic roots without asserting
full context or semantic qualification.

Review MOVEI_sp and move_from_sp for local word-pointer arithmetic.
The actual RTL recognizer and printer accept 84 cases in four
base/PDP-6 ABI71/72 profiles, with one MOVEI word each. Cover AC0,
AC1 and AC14, zero offset through the move form, and positive and
negative nonzero offsets including local address boundaries.
The independent guest oracle checks the masked 18-bit result, the
unchanged complete SP (including its left-half stack count), and
preservation of the other accumulators for seven SP values.
Restore the real SP before returning from each guest. The fixed SP
is not an allocatable result register and is excluded.

Sixteen fresh guest groups, 32 AAP/SIMH outcomes, 588 positive
vector checks and eight intentional negative outcomes. All pass
their expected outcome. Initial GDB probe failed because
stack_pointer_rtx is a C macro rather than a debugger symbol;
use the corresponding hard RTL register in the corrected probe.
Preserve the initial script, report and log. No compiler defect
was established by the initial harness failure.

Original dynamic ledger: 121 roots, 28 with bounded current
evidence (13 narrow-memory rebinds, 13 length/elision joins,
two stack-address reviews), 93 without such a current review
join. All qualification flags remain false. Actual stack-address
producer/allocation reachability, ordered requests and per-context
timing remain open. No new guest runs for the replayed length
matrices. No installation, commit, compiler source change or KA10
integration. Two manual audits registered; 36 pre-existing
ownership issues remain. Continue original dynamic contexts,
lowering and semantic groups before G6/G7.

Private work HOME/tmp/gcc-pdp6-length-root-rebind-v298.cCXw6qp7.
Manifest PDP6-GCC-DYNAMIC-LENGTH-STACK-20261207-V298.json.
SHA256 647322e0c0c8192952b840775f9d9485c1f9d899158836903384f99ee38385ac.
source_complete=false, deployment_ready=false.
