# PDP-6 GCC full-width coefficient repair and system promotion v444

2026-12-09. Continue from v425. System compiler v429, source commit
f268c7a277750d5d088bd3b58afc1484a530913b. Phase G remains open.

## Host-width arithmetic review

v426 executes 32 natural C configurations across both integer ABIs,
base/PDP-6 and O0/O1/O2/Os. Independent coefficient and constant
oracles cover bits 35/36, 61--64 and target-width boundaries. All
64 model runs pass, 131072 result checks, including zero discrepancies
in the physical redundant low-word sign. These checks alone did not
exercise every internal simplification.

A direct initialized-cc1 RTL probe exposes a wrong coefficient for
(x << 63) + x * 3: the signed host integer cannot represent positive
2^63 even though both target integer ABIs can. The first automated
probe v430 incorrectly read CONST_DOUBLE fields 0/1 rather than
1/2; v431 corrects the evaluator against rtl.h. Across 844 directed
cases v417 produces 404 correct folds, retains 428 expressions, and
produces 12 incorrect folds. Raw72 has the same underlying problem.
The forced guest v434 reproduces the defect in every one of 16
profiles on AAP and SIMH.

v429 factors wide coefficients using two target-word limbs, with
35 low payload bits for Native71 or 36 for Raw72. It accepts logical
shifts within target width and handles integer CONST_DOUBLE as well
as CONST_INT. Carry is computed modulo target width, and native
redundant sign is restored at final packing. Reuse the same physical
word packer for normalized wide constant negation. Existing
simplify-rtx.c shape/cost decision still avoids creating a multiply
when neither input was a multiply and the result remains a multiply.
No ABI or MD code number changes. Host build uses 64-bit HOST_WIDE_INT;
no claim about other host configurations.

Clean build v429 succeeds, 44 target/non-host files unchanged from
v389; all generated insn files exactly match v417. v431 now finds
746 correct folds, 98 legal retentions and zero wrong folds.
v434 test-only expand_mult dispatch feeds the real simplifier then
ordinary register allocation/output, with disabled-dispatch assembly
identity. 16/16 profiles and 32/32 model runs pass, including the
physical output words. v433 repeats v426: 32/32 configurations,
64/64 model runs and 131072 checks. v440 reuses earlier signed
division/expanded residual matrix: 32/32 cells, 64 model runs,
29184 word-result checks.

## Requalification

v432 replays 1386 frozen TUs, 1374 assemblies exact and 12 debug-only
differences with identical target objects versus v417. All 88
natural generator observations and 963893 events retained.
v435 combined unsigned optab/guard matrix: 64 model runs PASS.
v436/v437 actual directed matcher and split output rebind: 648
reference/replacement cases per model, 16 runs PASS.
v438 original and extended untyped ABI: 112 cells, 224 runs PASS,
plain/observer assembly identical.
v427 on v417 and v441 on v429 qualify code 187 surviving immediate
and literal alternatives with 120 actual RTL printer cases per
compiler, five inline instruction words per case, independent
opcode and literal relocation checks. On v429 2160 full-register
and memory oracle cases, 32 model outcomes including eight expected
negative-control outcomes. All expected outcomes hold. The original
reg/mem alternative is retired; it cannot be claimed as a current
positive witness.

496 fresh v429 model outcomes in these bounded matrices (including
the intended negative controls). No new full PDP-6 sweep.

## Acceptance index

v439 uses the real generators, MD parser and initialized compiler:
630 definitions, 625 codes, 64 profiles, zero unresolved profile
atoms, three omission/stale controls. v442 maps all 508 original
obligations (283 semantic, 121 dynamic, 104 lowering) to the current
definitions. Eight changed MD definitions (codes 98/503, 187,
534/535/536, 597, 619, 620) are explicitly identified. An initial
index assertion compared anonymous generated display names that
contain source line numbers; corrected to check stable definition
IDs and code/role/operand metadata. 450 historical static paths,
449 current paths and one retired code 187 old alt 0; old alts
1/2 map to new 0/1. All 104 lowering roots bound to v429 (103 PDP-6
applicable, DFSC KI10-only). Historical final producer and length
counts are labeled historical rather than silently attributed to
v429. Qualification flags remain open; current per-context producer,
ordered request and cost joins are still needed.

## System installation

The complete Git patch source-v443.patch reconstructs all eight
changed source files from archived 550d35f5. SHA256
0ad5c6da867e2ccb2fe57001ecd096bba31547b055f31859a0b22db67fe6a6a5.

Promote v429 as the working system compiler, not a G6/G7 release.
Back up v382 and atomically replace only cc1; existing driver and
all other deployment files remain byte-identical. Verify six
architecture/ABI selectors, 12 exact assemblies versus candidate,
selected libgcc identities, 64 installed extended ABI cells and
128 fresh model passes. Commit eight tested source files with
Theseus identity. Existing TODO modifications remain outside the
source commit. All eight committed source hashes match clean build.

Installed cc1 SHA256
a29a058cd279d1f4922ec9b9fb6bfb11fcd248238c0552dcaebc0ed65bf6656f.
Old cc1 SHA256
493a3f0bdc3204467e1d594b302378c05093097e729749a7f9d3e57e5c95e468.
Backup HOME/tmp/gcc-phase-g-system-v444.ay5Smq40/cc1-before-v444.
Candidate HOME/tmp/gcc-phase-g-coeff-v429.qjdCU8Vz.

Qualification manifest PDP6-GCC-PHASE-G-WIDE-COEFFICIENT-20261209-V443.json
SHA256 c6b4ee3fd0fb001e1344bbbe8a2f0b4d68ccdd6e086e02d5d5506b5c3b362bd7.
System manifest PDP6-GCC-PHASE-G-SYSTEM-COMPILER-20261209-V444.json
SHA256 b6052a50b3bd93cabbaa0b232597a3cce759659b5ace202771ed7110978f6042.
1462 testkit scripts; zero ownership issues.

Open: current final producer/length and per-context request/cost
joins, acceptance flags, G6/G7. No KA10 work.
