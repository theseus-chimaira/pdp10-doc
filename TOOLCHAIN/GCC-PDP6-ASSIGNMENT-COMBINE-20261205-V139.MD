# GCC PDP-6 assignment-combine correctness (G2.3, v139)

2026-12-05. Private v138/v139 comparison. Bounded closure of the
four assignment-combine obligations from v130.

## Failure and repair

The old exchange peephole used the same effective address for two
sequential operations even when the first register update changed
that address. For example, t=i; i=a[i]; a[i]=t with a[1]=3, a[3]=7,
i=1 incorrectly became EXCH 1,a(1). Correct result is i=3,
a[1]=3, a[3]=1. Old volatile and nonvolatile cases fail on both
AAP and SIMH. Guard EXCH against temporary overlap, changed address
registers, side effects and volatile memory; require death after all
three instructions. Keep stable-address exchange. Guard SETZB
against changed EA when the register clear precedes the memory
clear and against side effects in the address. Memory-then-register
clear remains eligible, including volatile memory with one store.
No separate old SETZB C-level failure established.

The literal halfword constructor and two associated peepholes now
require representable direct local halfword constants. Numeric
values must fit 18 bits; adjacent form must also allow +1. Symbolic
addends must fit the nonnegative signed-18-bit relocation domain.
Actual placement and relocation remain G3 obligations. Extended
address construction is not substituted by the local peepholes.
Adjacent-address construction checks distinct registers and death
after all three instructions, and uses plus_constant rather than a
raw CONST around a possibly non-symbolic expression. No new output
family. Synthetic constructor and predicate coverage is not proof
that C reaches either address peephole matcher.

## Qualification

Two old compiler cells, four expected failures on AAP/SIMH. New
assignment regression: 16 compiler cells across base/native166,
both ABIs and O0/O1/O2/Os; 32 guest checks pass. Three adjacent
fixtures (BLT crossover, aggregate copy and scalar-store v138):
24 compiler cells at O2/Os, 48 guest checks pass, assembly identical
before/after. Total 42/42 cells and 84/84 guest checks, including old
negative controls. 32 compact instruction controls retain stable
EXCH and ordinary/volatile SETZB in optimized builds. The invalid
indexed exchange is not retained. No workload-wide size or timing
benchmark claimed.

Separate predicate/constructor probe: 252 checks across four local
profiles and one extended KL10 rejection control. Both generated
address constructors produce the independently expected RTL and
recognize move_two_halves. Six numeric/local/external symbolic
literal-pair cases linked and executed in eight PDP-6 guest cells
on both ABIs and models. Extended control is host-only, not later
CPU qualification. The 20 GCC target archives are byte-identical.

## Source reconciliation

Five changed MD definitions: move_two_halves (116), four assignment
peephole2 rules (536-539). 562 unchanged definitions; 567 total,
562 generated rows. All 64 actual compiler profiles unchanged.
576 output paths (387 static, 189 dynamic) and 104 lowering roots
mapped; 132 dynamic output and 120 lowering bodies unchanged,
three lowering bodies changed. Generated output, codes, emit and
recognizer replay exactly. Four negative ledger controls reject.
Two rebase runs identical. Static test inventory and 795-script
ownership audit both pass with zero errors.

Tools in pdp10-testkit/tools: test-gcc-pdp6-assignment-combine-v139.py,
test-gcc-pdp6-halfword-constant-v139.py,
rebase-gcc-pdp6-assignment-combine-v139.py.
Regression: tests/semantic/regression/gcc-pdp6-assignment-combine-v139.c.
Manifests (pdp10-testkit/manifests):

* PDP6-GCC-MD-INVENTORY-20261205-V139.json
* PDP6-GCC-ASSIGNMENT-COMBINE-REPLAY-20261205-V139.json
* PDP6-GCC-HALFWORD-CONSTANT-20261205-V139.json
* PDP6-GCC-ASSIGNMENT-COMBINE-REBASE-20261205-V139.json

MD SHA256: 2d6b64576e24f2453a742dd2e325c30c83a4bf927a261ec8df8f0add551eaede.
Replay SHA256: 8f7d0640d0a51ac46d54fabf3d34452a040d22d079d81a9ed5d4952b45c5b166.
Halfword SHA256: de4daf3b934907036deed805d37e0a6654e9dc35b99446b2a547b29067e68b4f.
Rebase SHA256: fcc5218779a34879c1fa195cd05d7fca16f9336669955bf94c020ae26bee4da9.
cc1 SHA256: 9a2024d36d2edfbd5e7e7626348b899b7f955c16a54b74024d17886ec827f769.
Evidence: HOME/tmp/gcc-task-assign-v139.BnIY7klF.

G2.3 remains open for split pair MEM metadata, constant ADJBP count
narrowing and typed pointer wrap. G3-G7 remain open. No production
installation, commit or DAIMOS implementation change.
source_complete=false, deployment_ready=false.
