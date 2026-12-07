# PDP-6 GCC unsigned narrow floating conversion repair (G5, v225)

## Architecture defect

During the 20 remaining FP joins, the emitted opcode 0145 was
incorrectly treated as an immediate FADRI in v219 and the prior
v85/v113 conversion work. On Type 166 it is FADRL. AAP apr.c
IR_FP/FC_E fetch the addressed operand and IR_FP_REM/SAC2 store
MQ in AC+1. SIMH kx10_cpu.c explicitly selects the PDP6 memory/
long-result path for 0145. No emulator change is needed. The
old isolated probe initialized AC0 to zero and failed to check
AC+1. With AC0=encoded 1 and input 5, old normalization gives
6 and overwrites the adjacent fast AC. Direct isolated check
for AC1/AC4 and deliberately failing immediate oracle confirm
this; six complete old sequence controls also reproduce it.
Actual old compiler -O2 base/PDP6, native71/raw72: four linked
images fail the independent value oracle on both AAP and SIMH
(exit/fail_id=1/1). This is a compiler ISA-selection defect,
not a floating ABI or cost-model-only issue.

## Repair

Four machine patterns floatunsqisf2, floatunshisf2, floatunsqidf2, floatunshidf2 select the correct
Type 166 path (TARGET_166 includes the portable base). SF masks
upper bits, installs exponent, uses FADR AC,[0]. It reads a zero
literal and has no implicit AC+1 result. DF masks, installs
exponent, clears low result AC, then FADR high,low. Both narrow
integer domains are exactly representable, including zero; the
low word remains zero. Three/four instruction lengths unchanged;
SF adds a zero literal to the pool if not already present, DF
needs no additional literal. Later architectures retain original
FADRI. No new runtime helper or ABI change. Updated four PDP-6
sample constants and build dependency, preserve historical v113
header and SF widening cost. Only insn-output.c changes among six
tracked generated tables. Private rebuild, not a clean install.

## Qualification

| Check | Result |
| --- | ---: |
| Whole-sequence AAP timing/result intervals | 19068 |
| Old sequence controls | 6 |
| Current compiled profiles | 16 / 32 guests |
| Current conversion checks across both models | 10112 |
| Old negative profiles | 4 / 8 guests |
| KA10/KI10 unchanged compilation controls | 8 |
| Natural/synthetic floating hook checks | 16 / 384 |

Every 9-bit input and deterministic 18-bit stride plus power
boundaries, dirty upper bits, AC1/4/13, nonzero AC0 and guards
in all other fast ACs. Compare exact independent integer-to-float
result and the final PC; no unexpected register or zero-literal
change. Two executions of complete sequence fixture yield identical
samples. Timings are first-to-next IT0 across complete sequences
with single core bank, fast ACs, executive mode. Sample maxima
SF 23987 ticks, DF 25047 (QI and HI). The old v113 numbers used
matched caller controls and a defective opcode; do not interpret
this difference as a comparable slowdown or universal bound.
Regenerate new header from measured sample maxima, independent
exact sample-domain verification. All actual compiled images are
independently replayed before dual-model execution. 316 cases
per positive image; additional O2 SF AC2 guard. The original v116
hook expectations are updated only for the four affected prices;
all other synthetic checks unchanged, all 16 traces complete.
No physical timing or full later-CPU acceptance claim.

## Remaining work

Prior v224 2233/2253 inventory and 20 pending forms are historical;
actual v225 inventory not regenerated. The two 0145 forms cannot
retain immediate classification. Rebuild archives and G3, rebind
natural/synthetic/transaction/producer and floating evidence,
recompute forms. The other normalized FP joins are unfinished;
exploratory harness was not published. Retained exact V5 host
binaries and sources; concurrent V6/later DAS changes and DSH
Makefile separately recorded, no new native acceptance. No full
sweep, production install or commit. source_complete=false,
deployment_ready=false.

## Reproduction

Work: HOME/tmp/gcc-floating-join-v225.zEfwlFQc; private prefix
prefix-v225. Copy v220b build and rebuild cc1 with changed MD,
backend and generated dependency; old compiler unchanged.
The original and independently repeated whole-sequence TSVs
are identical. Registered scripts: tools/test-gcc-pdp6-narrow-float-v225.py, tools/audit-gcc-pdp6-narrow-float-price-v225.py, tools/test-gcc-pdp6-narrow-float-hooks-v225.py.
Evidence: guest-v225, repeat-price-v225, hooks-v225.log.
Final manifest: PDP6-GCC-NARROW-FLOAT-FINAL-20261206-V225.json.
SHA256: 6d3029ec66aa5083306bb3f7676c6f1eb6bdd51ca576eda2d773df54c9ac2e72.
