# PDP-6 GCC special movement and integer arithmetic contexts (v242)

Continue v241 with unchanged v240 cc1, retained V8 DAS. All 15
selected paths previously lacked an output witness: move_two_halves,
MOVS (two), EXCH, indexed IMULI (two), IMULB (two), mulsidi3
(three), MUL register/memory, DIV register/memory and immediate,
DIVM. Four base/PDP6 71/72-bit profiles, 514 printer cases per 71-bit
profile and 349 per 72-bit profile, 1726 total. Verify actual ABI bit,
current generated template and selected hard RTL operands/predicates,
matching operands, numeric halfword/address guards and ROTATE/ROTATERT
operator predicates. 90 RH18 literal relocations, exact literal values
and independently expected instruction fields. No DATA/BSS.

10560 word-transfer intervals, including EXCH independent AC and E
results, MOVS, MOVSM and two-half literals. 16552 integer arithmetic
intervals, successful signed IMUL/MUL/DIV with selected register pairs,
register/direct/indexed memory aliases and literals. All sixteen fast
ACs, core operand, PC and exact pulse timing checked. IMULB updates
both destinations; DIVM preserves the pair except actual E alias;
MUL and DIV pair results checked separately. Independent integer
results and inherited v213 Booth/division and v232 writeback timing
models; v231 ordinary word/EA model. Exclude exceptional arithmetic,
minimum AC multiplicand corner case, unsupported successful high-AC
divisor alias, zero immediate divisors and selected incompatible
physical aliases. No complete RTL recognition, all-flags or arbitrary
source reachability claim. 3 negative sample controls per family.

Two complete runs (r3, r5), independently built probes, actual
printer outputs, objects, vectors and samples byte-identical; each
run also repeats its machine samples. r5 strengthens the actual
71-bit ABI and rotation operator checks. Initial bind rejected new
live changes to DAS.SIXMD and das_native_runtime.h; explicitly bind
both to the existing hash-identical retained V8 snapshot, never
promote live DAS. One Python quoting error and unavailable
GDB macro constructor corrected to actual gen_rtx_fmt_ee. No new
compiler or assembler changes, no new guest runs. 2262 observed
bounded forms stay separate from synthetic static output contexts.

275/377 nonempty static templates now witnessed, 102 still lack an
output witness. Four zero-output and one split-only alternative
separate. All 283 prior semantic/RTL/operand/sequence obligations,
121 dynamic and 104 lowering roots remain open. Next selected group:
scalar QI/HI metadata and remaining test-mask contexts, followed by
floating and control/stack templates and multiword sequences.

Registered test: tools/audit-gcc-pdp6-special-context-v242.py.
Private work: /home/theseus/tmp/gcc-special-context-v242.EXatGdUV.
Manifest: PDP6-GCC-SPECIAL-CONTEXT-FINAL-20261206-V242.json.
SHA256: 15c82b58ab6b8998e494f20169c837dcf80682837f41fa21892de1ee929844cb.
source_complete=false, deployment_ready=false.
