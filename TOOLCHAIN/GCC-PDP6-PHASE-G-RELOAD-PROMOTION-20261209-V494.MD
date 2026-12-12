# PDP-6 GCC Phase G memory subreg and reload repair V494

The additional V480 unit-boundary audit is complete for the
confirmed function/reload defects. The working compiler is now
the independent clean V489 build.

## Defects and repair

V481 probes the V476 candidate directly. fixup_memory_subreg uses
SUBREG_BYTE as a physical word displacement: DI at AC4+12 gives
SI at AC4+16, MEM_OFFSET64 instead of AC4+13, MEM_OFFSET52.
Narrow fixup also produces an internal error in change_address_1
in the tested late validated context. eliminate_regs reproduces
the wrong SI address and incorrect HI/QI addresses and metadata.
V482 invokes alter_reg in initialized reload state with a shared
two-word slot and narrower pseudo modes having a wider reference
extent. SI/HI/QI views extend to FP+4/+6/+7 instead of the second
physical word.

V483-V485 reuse the V472 physical memory-subreg helper in
fixup_memory_subreg and eliminate_regs. Preserve a narrow selected
value and paradoxical note views; do not treat field wrappers as
raw MEMs in function.c's extract/insert optimization. Spill slots
have a canonical aligned word-storage base and rounded C-unit
extent. Reused slots retain the actual allocated extent and
shared alias set. Pseudo views select the low physical word or
explicit field; no extra frame allocation for reuse. make_memloc
takes the underlying MEM address, not the ZERO_EXTRACT value.
The final slot alignment is 36 bits. No change to the MD
definitions or target ABI.

V483 initial relink referenced a function-local CEIL_ROUND macro;
V484 corrected it. V490 initially reused seed.s for the isolated
spill probe and overwrote the normal completed assembly; V491
separates the files. Neither failed harness/build is accepted as
successful evidence.

## Qualification

V491 and independent V489/V492 each pass 480 actual subreg and
elimination cases and 56 spill geometry/make_memloc scenarios,
covering both ABIs and base/PDP6. The spill probe invokes actual
alter_reg with controlled pseudo state at its initialized entry
and terminates there; it is not itself a complete guest execution.
All 800 earlier lowpart RTL/metadata checks pass on the clean
build. V487 and V492 actual fixup guest injection, normal remaining
compiler pipeline, all16 profiles/32 model runs/3648 checks PASS
on each build. V492 lowpart guest all12 profiles/24 model runs/
5616 checks PASS. Independent-TU alias32/32 PASS. V488 private
relink pressure all16 profiles/32 fresh model runs/6272 checks
PASS; the pressure report is explicitly bound to the private
relink, not claimed as execution by the independently built cc1.

V486 and V492 compile the frozen 1386 corpus TUs. V493 binds
1374 exact assemblies and 12 presentation-only differences with
identical objects to V191; all1386 target objects unchanged.
All16 previously changed packed images/maps reassembled or
relinked exactly, 32 retained V191 model outcomes. No new full
PDP-6 guest sweep. Eleven generated instruction files and the
44 non-host deployment files match the historical baseline.

## Promotion

Source commit 5c706d2ccbffec9c92a7ae10364e445cc937263b
(Unify PDP-10 memory subreg and spill-slot address units).
Eight source files, 212 insertions/241 deletions. Exact patch
relative to ecf953f8, reconstructed source checked:
0137850b105e132cb9f9d9bf7de9187089f48e051835d7824ce884ed5d27737d.
Pushed master, remote head checked. Atomic replacement of cc1
only; 47 other installed files unchanged, target archives and
tools unchanged (KCC not in this GCC-only audit).
Installed cc1 SHA256
85ca282cf72c0f0b3c4f6e7b41f220090bb3a046111a4216bcce172c0cf81dd5.
All32 postinstall alias outcomes PASS, driver selects exact cc1.
Previous V191 compiler backup:
HOME/tmp/gcc-phase-g-reload-repair-v483.I8GulIQh/promotion-v494/cc1-before-v494.

Manifest PDP6-GCC-PHASE-G-RELOAD-PROMOTION-20261209-V494.json
SHA256 fee75b4dff556ff86bd80fe86d1688920ca2d3f91e0262bcf7e87b999542c25f.
Evidence HOME/tmp/gcc-phase-g-reload-repair-v483.I8GulIQh.
Testkit1497 scripts/zero ownership issues. Source commit pushed;
testkit and documentation checkpoint maintained locally, without
staging unrelated pending project changes.

Resume G5 current source/producer/context evidence joins against
installed V489, narrow/width/residual semantic and timing/request
obligations. V469 remains historical evidence and V494 is not a
claim of final G5/G6/G7 acceptance or all generic caller correctness.
No KA10 integration yet.
