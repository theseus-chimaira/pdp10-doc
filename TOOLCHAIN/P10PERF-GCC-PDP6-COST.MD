# GCC PDP-6 execution costs

The compiler is the sole consumer of these execution-price estimates.
For the current functional header names, selection rules and retained
ABI domains, see [GCC-CLEANUP.MD](GCC-CLEANUP.MD). These are nominal or
sampled Type 166 estimates, not physical hardware measurements.
The detailed records below retain their original dated qualification,
source commits and measurement provenance. Their old installation
commands, file names and remaining-work statements describe those
checkpoints, not the current release.

## Initial word arithmetic

Historical record: 2026-12-03; original checkpoint V1.

Date: 2026-12-03. GCC commit 3976f2c7; testkit commit 4fe20491.

### Scope

GCC is the sole consumer of compiler execution prices. KCC remains
unchanged and is retained as a workload for validating timing models.
The processor completion order remains PDP-6, KA10, KS10, KI10, KL10.
This adapter is a limited integration milestone, not a complete price
table or a release of the source-complete timing model.

### Integration

pdp10_speed_cost_v1 in gcc/config/pdp10/pdp10.c is called from two
RTX_COSTS case groups. It returns -1 for unsupported expressions,
preserving their original cost logic. The first implementation
accepts ordinary SImode SET expressions with a register first operand,
and a supported register or constant second operand. It excludes
extended addressing, size optimization, other architecture/tuning
targets and the implicit portable default. Explicit base architecture
with PDP-6 tuning is accepted. A different explicit tune overrides
the PDP-6 architecture selection.

The nominal IT0-to-IT0 ticks are normalized to the GCC cost units:
ceil(4*ticks/4351), with 4351 the measured AC-to-AC MOVE.
This upward conversion and the conservative unknown arithmetic
carry term are initial scalar policy choices, not calibrated
hardware measurements.

| Expression | Operand | Ticks |
| --- | --- | ---: |
| PLUS (ADD) | AC | 5701 |
| MINUS (SUB) | AC | 5901 |
| PLUS (ADDI) | nonnegative 18-bit constant | 5321 |
| PLUS (SUBI) | negative 18-bit constant | 5521 |
| AND/IOR/XOR | AC | 4831 |
| AND/IOR/XOR | unsigned 18-bit constant | 4451 |
| ASH/LSH/ROT | ordinary constant count | 4650 + 75*count |

Rotation counts use the shorter equivalent direction. ADD and SUB
include the verified maximum 705-tick arithmetic carry allowance.
Sources are the testkit PDP6-PRICE-FORMS, PRICE-CONTROL and
PRICE-ADDSUB-MODEL 20261203 V1 manifests. The existing MULT/DIV
costs include semantic and register-pressure constraints on RTL
expansions; no single hardware instruction price replaces these.
No changes to the portable ISA selection, instruction templates,
register layout, KCC or emulator are part of this commit.

### Validation

Private baseline and candidate builds use a common snapshot of
GCC 56e328d3 with the already-present unrelated native-subtraction
working-tree edits in pdp10.h and pdp10.md. The candidate adds
only the pricing adapter. Neither the installed compiler nor
the existing build directories were modified. The source commit
excludes the unrelated edits; a clean-commit-only build was not
separately executed.

Both builds pass the same 372 PDP-6 GCC semantic cells (32 native,
340 base, all registered optimization levels). Generated assembly,
opcode counts and per-cell timing are identical. Each build executes
1213389 intervals and 8152406869 nominal ticks. The comparison
therefore establishes no observed regression and no observed
optimization gain for this sample selection.

A direct debugger check of the first call from rtx_cost returns
6 for -march=pdp6 -O2 and for -march=base -mtune=pdp6 -O2.
It returns -1 for -march=base -O2, -march=ka10 -O2,
-march=pdp6 -Os and -march=pdp6 -mtune=ka10 -O2.
The targeted compile probe for PDP-6, base, KA10, KI10, KS10
and KL10 at O2/Os also produces identical assembly across builds.

Evidence: HOME/tmp/gcc-pdp6-price-v1.Uz0Xr3xM.
The candidate is not installed into PDP10_PREFIX.

### Remaining

Extend the source-derived inventory and the compiler-facing adapter
to all required forms, including expansion-aware MULT/DIV, moves,
memory addressing, byte operations and floating point. Establish a
common offline price generation and scalar selection policy rather
than scattering costs. Preserve size-first optimization and existing
semantic guards. Require complete coverage and comparative semantic,
size and timing gates before declaring a processor price model
ready for deployment. No corresponding KCC integration is planned.

## Word multiply and signed divide

Historical record: 2026-12-03; original checkpoint V2.

Date: 2026-12-03. GCC commit ed374bbe; testkit commit 2e6dc7b4.

### Scope and implementation

GCC remains the sole compiler price consumer. The v1 adapter's
single-word addition, subtraction, logical and constant-shift
prices are retained. The v2 adapter adds estimates for simple
word-mode MULT and signed DIV/MOD expressions with a register
first operand and register or integer constant second operand.
It preserves the legacy unsigned division reciprocal-selection
guard, unsupported-expression handling, all other processors,
portable defaults without explicit PDP-6 tuning, and -Os.
No instruction templates or KCC code changed.

The new offline generator in pdp10-testkit,
tools/derive-gcc-pdp6-prices-v2.py, extracts unique measured
fixed-path components from the versioned CONTROL, ADDSUB-MODEL
and MULDIV-MODEL manifests. It generates
gcc/config/pdp10/pdp6-prices-v2.h. GCC does not need testkit or
Python to build. The generated header has an explicit make
dependency. To reproduce or check it from the testkit checkout:

    python3 tools/derive-gcc-pdp6-prices-v2.py --check \
        "$HOME/git/pdp10-gcc/gcc/config/pdp10/pdp6-prices-v2.h"

The adapter uses the existing ceil(4*ticks/4351) normalization.
All values are nominal Type 166 logical ticks, not hardware
calibration.

### Word multiplication

mulsi3 expands to MUL/MULI, the low-word sign correction
(TRNE, TLOA or TLZ), and up to two register copies. The estimate
includes both copies even when allocation can eliminate them.
The fixed MUL/MULI/core-literal base prices are 10502/10122/14142.
The sign correction costs 9780 and the copies 8702 ticks.

For a known 36-bit constant multiplier, count its transitions
from a previous bit of zero: 0-to-1 costs 365+705 ticks,
1-to-0 costs 165+705 ticks. The unknown multiplicand uses the
maximum carry allowance at each transition. An unknown register
multiplier uses the 18-pair maximum over the 36 transition
positions. These are conservative model-derived arithmetic
estimates, not expected latencies and not exact post-reload
costs. Unknown memory operands, spill costs and wider expansion
forms are not priced by this addition.

### Signed division

On Type 166 the backend uses the full signed dividend pair and
DIV rather than native IDIV, because of the IDIV minimum-value
corner. The estimate uses the appropriate DIV fixed component
and a conservative successful-path arithmetic allowance of
37*(365+705) + 4*870 + 450 = 43520 ticks, covering the division
arithmetic, possible restoration, negation and sign setup.
The full expansion estimate includes MOVE, ASH -35 and possible
register copies, with the SETZ/CAIN test for a register divisor.
The constant +1 case has a separate short-path estimate.
Division by zero is not priced. The unsigned reciprocal-division
guard is unchanged. The price is not a certified general bound
for exceptional operands or arbitrary instruction/address forms.

### Regression

Private same-source baseline and candidate builds include the
same unrelated preexisting native-subtraction changes. Both
pass the original 372-cell semantic selection with identical
assembly, 1213389 execution intervals and 8152406869 ticks.
The focused comparison adds two C fixtures, each with four
native and four portable base optimization profiles. All 16
cells pass in both builds. The native multiplication fixture
checks seven constants and eight full-width inputs, including
the signed-bit boundary and alternating-bit patterns. The
signed division fixture checks quotient and remainder for
variable divisors and constant three, including INT_MIN.

| Native multiply | Before ticks | After ticks | Before resident words | After resident words |
| --- | ---: | ---: | ---: | ---: |
| O0 | 14152279 | 10125679 | 880 | 833 |
| O1 | 5119124 | 4776229 | 736 | 730 |
| O2 | 4135331 | 3791276 | 713 | 707 |
| Os | 4398531 | 4398531 | 713 | 713 |

Resident counts are decoded DXR image words plus BSS reservation,
not file bytes. BSS is 514 words in all eight images. Peak stack
at O0 decreases from ten to eight words; at O1/O2/Os it is
unchanged. The focused signed division and portable-base cells
are unchanged. The separate multi-CPU compile comparison retains
identical code on base, KA10, KI10, KS10 and KL10, and at -Os.
A wider constant-multiplier compilation shows the new shift/add/
subtract choices for 13,19,23,29,37,42 and 123.

The focused speed and resident size improvements establish a
benefit for these tested programs, not a global optimization
claim. The generator check passes, and script ownership audit
reports 661 scripts, zero issues.

Evidence: HOME/tmp/gcc-pdp6-price-v2.26uHImjT.
Both compilers were built privately. The candidate is not
installed into PDP10_PREFIX. The source commit excludes the
unrelated native-subtraction edits; the validation snapshots
include them.

### Remaining

Complete source-derived instruction-form reachability, wider
and unsigned arithmetic expansions, memory/address, byte and
floating pricing. The conservative scalar policies remain
subject to broader correctness, size and timing validation.
Full deployment requires the processor coverage gate. Do not
change KCC's optimizer. Continue PDP-6 before KA10, KS10, KI10
and KL10.

## Aligned memory and floating operations

Historical record: 2026-12-03; original checkpoint V3.

Date: 2026-12-03. GCC commit 6c94e3d5; testkit commit 66c11502.

### Scope

GCC remains the sole compiler price consumer. V3 extends the v2
adapter to aligned SImode/SFmode memory reads, ordinary memory-source
integer arithmetic, and rounded SF arithmetic. The first operand of
a binary expression must still be a register. The new MEM case
prices a standalone aligned word load in SET context. Direct local
addresses and ordinary index-register or register-plus-constant
addresses are supported. Indirect addresses, packed or unaligned
operands, wider modes, unsigned division and other unsupported RTL
shapes retain the legacy cost rules. The general ADDRESS_COST and
MEMORY_MOVE_COST hooks remain unchanged. Other processors, portable
defaults without explicit PDP-6 tuning and -Os retain prior behavior.

### Price generation and selection

The offline generator
pdp10-testkit/tools/derive-gcc-pdp6-prices-v3.py imports the
previous generator's manifest reader and produces the checked-in
gcc/config/pdp10/pdp6-prices-v3.h. The v3 header imports v2.
GCC builds require no emulator or Python. To verify the header:

    python3 tools/derive-gcc-pdp6-prices-v3.py --check \
        "$HOME/git/pdp10-gcc/gcc/config/pdp10/pdp6-prices-v3.h"

The normalization remains ceil(4*ticks/4351). The integer core
ADD/SUB prices include the verified full carry allowance.

| Operation | Register | Core |
| --- | ---: | ---: |
| ADD | 5701 | 9341 |
| SUB | 5901 | 9541 |
| AND/IOR/XOR | 4831 | 8471 |
| FADR | 10012 | 13652 |
| FSBR | 10651 | 14291 |
| FMPR | 14482 | 18122 |
| FDVR | 33007 | 36647 |

All values are nominal logical ticks. The four floating prices
are scalar tuning estimates: the largest verified direct-operand
sample from FLOAT, ROUND-ADDSUB and FP166 manifests, not proven
maxima for arbitrary floating operands. Rounded SF patterns map
to FADR/FSBR/FMPR/FDVR. Constant floating literals use core prices.
This policy does not replace the independently validated FP166
operand model or claim a complete static FAD/FSB timing formula.

Aligned word MOVE from core costs 8471 ticks. Indexed memory
expressions add a conservative 1350-tick estimate: the measured
645-tick indexed fast-operand path difference plus 705 ticks of
carry allowance. Core reads may overlap some or all of this
latency. The allowance is not a certified arbitrary-index bound.

A memory-source MUL includes the core base, full unknown-multiplier
Booth allowance, low-word correction and two copies as in v2.
The signed memory-divisor expansion forces the divisor to a
register, so the estimate adds the load to the register DIV path.
The generated STORE_CORE and INDIRECT_ALLOWANCE components
(5650 and 4700 ticks respectively) are not yet consumed by GCC.
No pricing is added for arbitrary indirect-word contents.

### Validation

The private v2 candidate binary from the previous milestone was
preserved as the baseline. The same private source snapshot and
build directory were reused for v3 after verifying the compiler
target sources matched the current checkout. The two builds
include the same unrelated native-subtraction working-tree edits;
the pricing commit excludes those edits.

The previous 372-cell semantic selection, the two v2 focused
arithmetic fixtures (16 cells), and the new mixed memory/SF
fixture (8 cells) pass for both compilers. All 396 paired cells
have identical generated assembly and measured metrics.

| Metric | V2 | V3 |
| --- | ---: | ---: |
| Semantic passes | 396 | 396 |
| Instruction intervals | 1228157 | 1228157 |
| Logical ticks | 8264790197 | 8264790197 |
| Summed object words | 179870 | 179870 |
| Summed resident words | 423122 | 423122 |

Resident words are decoded DXR image plus BSS reservation; object
words are decoded text/data/BSS, not file bytes. All paired timing
reports have matching model identities. The mixed fixture uses
volatile inputs and non-inlined functions to exercise aligned
direct/indexed integer and floating accesses with exact expected
results. Debugger checks return 1350 from the memory address
surcharge helper and 10012 from the SF helper during explicit
PDP-6 O2 compilation. Cross-CPU O2/Os compilation of the fixture
produces identical assembly for PDP-6, base, KA10, KI10, KS10
and KL10. No new optimization gain is demonstrated.

Generator verification passes. Script ownership audit: 662 scripts,
zero issues. Evidence: HOME/tmp/gcc-pdp6-price-v3.cE8rYdeo.
Candidate not installed. No KCC or emulator modification.

### Remaining

Price unsigned and multiword expansions without weakening the
reciprocal-division correctness guard. Extend pricing to reachable
byte and indirect forms, memory-result instructions, and other
GCC RTL contexts. Complete the source-derived instruction-form
inventory and static floating ADD/SUB timing model. Replace
sample-based scalar estimates with better justified policies as
evidence permits, and require complete coverage before deployment.
PDP-6 remains active before KA10, KS10, KI10 and KL10.

## Unsigned divide and register pairs

Historical record: 2026-12-03; original checkpoint V4.

Date: 2026-12-03. GCC commits 6f517f8c and 60f5eebb;
testkit commit 78d2e123.

### Scope

GCC remains the sole compiler price consumer. V4 extends the
ordinary Type 166 speed cost adapter to unsigned SImode DIV/MOD
and selected register-pair 71-bit arithmetic and constant shift
expansions. Other processors, portable defaults without explicit
PDP-6 tuning, -Os, wider division, and unsupported RTL forms retain
their previous price rules.

### Legality versus profitability

The original low UDIV/UMOD cost discouraged generic reciprocal
multiplication because a normalized 71-bit DImode value cannot
represent every 72-bit product. Increasing the execution estimate
without an independent correctness constraint could admit that
expansion. The new TARGET_NO_RECIPROCAL_HIGH_PART hook in
expand_mult_highpart explicitly declines SImode reciprocal
high-product expansion for the active Type 166 speed profile with
71-bit DImode. It is conservative for signed as well as unsigned
reciprocal calculations; this is not a new high-product algorithm.
The generic default is false and other target profiles retain their
existing behavior. The previous positive-constant direct division
hook and fallback costs remain in place.

### Scalar estimates

The generated pdp6-prices-v4.h imports v3. Its fixed components
come from the versioned CONTROL and ADDSUB-MODEL manifests.
The testkit generator derive-gcc-pdp6-prices-v4.py can verify the
header with --check. The GCC build requires no Python or emulator.

Unsigned division estimates include the positive-divisor DIV
sequence with dividend-pair setup, sign-bit clearing, the v2
arithmetic allowance and result copy. The general divisor path
includes its special +1 handling and high-bit compare path;
the longer ordinary path is selected. Memory operands include
the forced word load where applicable. These are scalar tuning
estimates before reload, not exhaustive latency bounds.

The DI estimates include the actual register-pair ADD, SUB and
MUL templates, carry branch and sign normalization, and possible
register copies. SUB uses the longer portable complement/add
estimate for both native and portable configurations; the initial
implementation depended on a macro belonging to concurrent
uncommitted native-subtraction work. The follow-up commit removes
this dependency. Constant shifts from 0 through 70 use the
combined shift base and per-position term, plus the packing and
sign-restoration sequences applicable to the template. Variable
counts, nonregister DI arithmetic operands and wider division
are not covered by this addition.

### Validation

The private v3 binary was preserved as baseline; the v4 compiler
was built using the same private source and build directory.
Both builds contain the same unrelated native-subtraction
working-tree edits. The pricing commits exclude those edits.
A clean-commit-only compiler build has not been run.

The expanded selection contains 171 registered sources. Four
unregistered imported sources were excluded after the runner
rejected the initial selection before executing it. The new
fixture gcc-pdp6-price-wide-v4.c checks 71-bit addition,
subtraction, multiplication, and left/right shift boundaries
using independently computed modular expected values.

Both the v3 baseline and final v4 candidate pass all 724 cells.
All paired assembly, measured execution ticks and decoded
object/resident sizes are identical.

| Metric | V3 | Final V4 |
| --- | ---: | ---: |
| Semantic passes | 724 | 724 |
| Instruction intervals | 3856461 | 3856461 |
| Logical ticks | 27133854858 | 27133854858 |
| Summed object words | 387884 | 387884 |
| Summed resident words | 812016 | 812016 |

The initial v4 candidate also passed all 724 cells. The complete
regression was repeated after removing the macro dependency.
A debugger check on the initial v4 build returned null from
expand_mult_highpart for large-constant division, and the unsigned
cost helper returned 93124 ticks (0x16bc4). The initial multi-CPU
O2/Os compile comparison was identical. No additional optimization
gain is demonstrated by this suite. Generator verification and
ownership audit passed (663 scripts, zero issues).

Evidence: HOME/tmp/gcc-pdp6-price-v4.MoMj3mr3.
Final candidate: cc1-candidate-v4-3.
Candidate not installed. No KCC or emulator modification.

### Remaining

Price reachable wider division and other runtime expansions,
nonregister multiword arithmetic, memory-result and byte
instructions and indirect addressing. Complete the source-derived
instruction-form inventory and coverage gate. The static floating
ADD/SUB model and scalar policy still require improvement.
PDP-6 remains active before KA10, KS10, KI10 and KL10.

## Wide division and byte loads

Historical record: 2026-12-03; original checkpoint V5.

Date: 2026-12-03. GCC commit 6356af55; testkit commit bfeebb80.

### Scope

GCC remains the sole compiler price consumer. V5 extends the
ordinary Type 166 speed cost adapter to the signed and unsigned
71-bit division/remainder runtime and simple 9-bit byte loads.
Other processors, -Os, implicit portable tuning, and unsupported
RTL forms retain their earlier costs. The reciprocal high-product
legality guard introduced in v4 is unchanged.

### Runtime estimates

The generated pdp6-prices-v5.h imports v4. Its components are
extracted from the CONTROL, TRANSFER, OPERANDS and MULDIV-MODEL
manifests by testkit's derive-gcc-pdp6-prices-v5.py. The generated
header can be verified with --check. The GCC build requires neither
Python nor an emulator.

libgcc1.s under L_divdi3 contains the public __divdi3, __moddi3,
__udivdi3 and __umoddi3 wrappers and the __p010_udivmoddi4 core.
The argument and result convention is AC1:AC2 and AC3:AC4.
The narrow core has a divisor-one shortcut, one IDIV for a
single-limb numerator, or two DIV operations. For known positive
constants fitting the low 35-bit limb, the cost uses the longer
ordinary narrow path, or the divisor-one path. Other admitted
divisors use the general restoring path with 0107 octal (71)
iterations. The loop estimate includes the numerator and remainder
shifts, sign-bit tests, comparison and subtraction branches, and
loop control. The count conservatively includes some mutually
exclusive branches; it is not an exact executed path.

The wrapper estimate includes argument/result copies, preservation
of saved registers, calls and returns, remainder selection and,
for signed operations, absolute-value conversion, optional result
negation, and sign restoration. Constants include two literal
loads. Unknown operands use the conservative general estimate.
Zero constants and unmodeled operand shapes are declined.
These are nominal tuning estimates, not certified execution
bounds or independent measurements of each runtime path.

### Byte loads

Only QImode memory operands with subword alignment, no MEM_EXPR
or scalar metadata, and a register or PRE_INC register address
qualify. LDB and ILDB sample maxima (15863 and 17393 ticks) come
from the 9-bit AC-held pointer rows in the OPERANDS manifest,
with direct outer address and the measured inner/data classes.
Signed extension adds TRNE plus the immediate logical price
for ORCMI. Loads with complex field metadata, arbitrary
indirection, halfword paths, stores and memory-result arithmetic
are not covered by this addition. Sample maxima are not universal
timing bounds for all pointer contents.

### Regression

The private v4 baseline and v5 candidate use the same unrelated
native-subtraction edits, excluded from the pricing commit.
The expanded selection adds gcc-pdp6-price-runtime-v5.c (eight
cells) to the previous 724-cell suite. The fixture checks unsigned
wide division and remainder against independent integer results,
signed narrow division and remainder, signed and unsigned 9-bit
loads and incremented-pointer loads. Both compilers pass all
732 cells. The generated assembly and measured metrics are identical.

| Metric | V4 | V5 |
| --- | ---: | ---: |
| Semantic passes | 732 | 732 |
| Instruction intervals | 3950178 | 3950178 |
| Logical ticks | 27641811071 | 27641811071 |
| Summed object words | 390405 | 390405 |
| Summed resident words | 820033 | 820033 |

Debugger checks confirm that the wide-divider and byte-load
helpers return 10933140 and 15863 ticks respectively during
explicit PDP-6 O2 compilation. Cross-CPU O2/Os compilation of
the focused fixture produces identical assembly across versions.
No additional optimization gain has been demonstrated.

A separate clean-source candidate build excludes the two unrelated
native-subtraction changes and succeeds. The clean candidate passes
all eight focused runtime/byte cells. The full 732-cell paired
comparison uses the original identical working-tree edits in both
builds, not the clean candidate. No installed compiler was replaced.

### Inventory

The timing audit reports 732 complete cells, 3950178 intervals,
126 observed opcodes and zero unpriced intervals. The lexical
inventory run against the precommit source snapshot includes
128 source files (including KCC), 324 candidate mnemonic
spellings and 120 spellings generated by the GCC sweep.
No generated spelling is missing from the lexical inventory.
The candidate inventory deliberately includes inactive branches,
and does not establish source-complete reachability, operand
form coverage or a complete compiler price table.

Generator verification passed. Script ownership audit:
664 scripts, zero issues.

Evidence: HOME/tmp/gcc-pdp6-price-v5.Y06H0HmK.
Candidate not installed. No KCC or emulator modification.

### Remaining

Finish source-derived reachability and instruction-form acceptance,
memory-result and remaining byte/indirect prices, nonregister
multiword arithmetic, floating add/subtract static pricing and
the deployment gate. Avoid confusing a fully priced dynamic
workload with full compiler-emittable coverage.
PDP-6 remains active before KA10, KS10, KI10 and KL10.

## Memory updates and byte pointer classes

Historical record: 2026-12-03; original checkpoint V6.

Date: 2026-12-03. GCC commits 81ff8fa5 and 3818a4bd;
testkit commit be9955ab.

### Memory access pricing

V6 retains the earlier GCC-only Type 166 cost policy. The generated
header pdp6-prices-v6.h adds separate ordinary core memory and
both-result arithmetic and logical prices. It also distinguishes
AC-held and core-held nine-bit byte pointer classes, load/deposit
and incrementing/nonincrementing operations. The generator
derive-gcc-pdp6-prices-v6.py extracts components from CONTROL,
OPERANDS and ADDSUB-MODEL. Its --check verifies the committed
header without changing it.

| Instruction | Core ticks |
| --- | ---: |
| ADDM | 9086 |
| ADDB | 9606 |
| SUBM | 9286 |
| SUBB | 9806 |
| ANDM/IORM/XORM | 8216 |
| ANDB/IORB/XORB | 8736 |

| Byte operation | AC pointer | Core pointer |
| --- | ---: | ---: |
| LDB | 15863 | 19983 |
| DPB | 15958 | 20078 |
| ILDB | 17393 | 21808 |
| IDPB | 17488 | 21903 |

The byte values are sample maxima for measured classes, not
exhaustive operand bounds. The byte cost helper accepts ordinary
QI MEMs without field/scalar metadata, with subword alignment
and a register, PRE_INC register, or simple core-held pointer.
The core-held pointer estimate adds the applicable outer address
allowance. Arbitrary pointer contents, field expansions and
indirection chains remain outside the verified model.

Ordinary SI/SF word accesses admit the direct and indexed classes
and a simple one-level indirect form. A hard AC0 word address
prints as indirect @0 rather than indexing. The scalar estimate
uses the measured 4700-tick core-indirect allowance and, where
applicable, the existing conservative 1350-tick index allowance.
It is not a certified arbitrary-address bound.

The RTX_COSTS hook recognizes a complete SET with a simple
memory destination and register source, including plain word
stores, byte deposits and register-source integer memory-result
arithmetic. It does not infer a destination from SET_SRC.
Actual use of this whole-SET hook by ordinary optimization
passes has not been demonstrated; the both-result constants
are available but not yet used by a pattern-aware consumer.
The register allocator's MEMORY_MOVE_COST hook now uses
measured word load/store components for SI/SF. Both round to
two register-move units, the previous value. Other modes retain
the prior heuristic, since a QI spill is not necessarily a
packed-byte access. Size mode and other processor profiles
retain their original prices.

### Compiler correctness: unfinished fastcall ABI

The source inventory exposed an existing compiler defect:
the accepted fastcall attribute emits the placeholder
"jrst (?)" on return, and the symbolic call template contains
"jsp ?,%L1". The reproducer compiled to invalid return assembly
with both v5 and v6. No supported fastcall ABI, register
assignment or regression was found in the repository.

Commit 3818a4bd rejects fastcall explicitly at attribute handling
and removes the invalid output alternatives. This is a diagnostic
for an unimplemented feature, not a new calling convention or
silent fallback. A future real ABI would require coordinated
caller, callee, indirect-call and register-allocation semantics.
Normal calls and returns remain unchanged.

The new manual test-gcc-fastcall-reject-v1.py checks 54 rejected
declarations, definitions and function types across PDP-6, base,
KA10, KI10, KS10 and KL10 at O0/O2/Os, and 18 ordinary compile
controls. All passed. It remains manual until the corrected
compiler is installed.

### Validation

The private v5 baseline and v6 pricing candidate pass all 740
semantic cells. The selection includes the previous 732 plus
eight cells from gcc-pdp6-price-memory-result-v6.c, which checks
word read-modify-write, byte deposits, pointer increments and
preservation of adjacent packed bytes.

| Metric | V5 | V6 |
| --- | ---: | ---: |
| Semantic passes | 740 | 740 |
| Instruction intervals | 3950958 | 3950958 |
| Logical ticks | 27648258327 | 27648258327 |
| Summed object words | 391483 | 391483 |
| Summed resident words | 825311 | 825311 |

All paired assembly and metrics are identical. Debugger checks
confirm the allocator uses the new move hook (two units) and
the existing byte-load path returns 15863. The cross-CPU O2/Os
compile comparison is unchanged. No new optimization gain is
demonstrated. The combined pricing and fastcall candidate also
passes all 740 cells with identical assembly, opcode counts and
timing to the pricing-only candidate.

The private snapshots include the same unrelated native-subtraction
edits, excluded from both commits. No clean-only v6 build was
performed. The installed compiler was not changed.

### Inventory

The full dynamic timing audit reports 740 complete cells,
3950958 intervals, 126 observed opcodes and zero unpriced
intervals. Refreshed lexical inventory after the fastcall
correction reports 323 candidates (including KCC), 236 GCC
candidates and 121 generated mnemonic spellings. All generated
spellings have direct opcode samples. The accumulated direct
manifests contain 340 distinct opcodes.

Seventeen unsampled GCC lexical candidates remain: ADJSP, DADD,
DDIV, DFAD, DFDV, DFMP, DFSB, DMOVE, DMOVEM, DMOVN, DMOVNM,
DMUL, DSUB, EXTEND, FIX, FLTR and JFFO. They concern later
processor instruction families; their exclusion still requires
target-specific source reachability review. The previous unsampled
JSP candidate was removed by the fastcall correctness fix.
Lexical membership and direct opcode samples alone do not prove
all operand forms, dynamic lowerings or linked runtime coverage.

Generator verification passed; script ownership audit reports
666 scripts, zero issues. Evidence:
HOME/tmp/gcc-pdp6-price-v6.xvaumM3H.

### Remaining

Complete the source-derived reachability/form gate, including
dynamic mnemonic/assembler rewrites, reachable runtime objects,
nonregister multiword arithmetic, remaining byte/extract and
store forms, and floating add/subtract static pricing. Do not
equate whole-SET price availability with proven optimization
use. Complete deployment validation before proceeding to KA10.
KCC and production emulator remain unchanged.

## Effective address and carry costs

Historical record: 2026-12-03; original checkpoint V7.

Date: 2026-12-03. GCC commit 648e7594; testkit commits
e6c5eb8d and 6f13e689.

### Cost integration

The Type 166 speed-only adapter now includes pdp6-prices-v7.h
and pdp6-cost-model-v7.h. The existing hook entry point and
target-selection policy are retained. The model runs in the
host compiler; it adds no guest-side code or timing tables.
The compiler build does not depend on testkit or an emulator.

For a known unsigned 18-bit Y or immediate operand, the
maximum carry length with an unknown 36-bit input is zero
if Y is zero, otherwise 36 minus the number of trailing zero
bits in Y. The extra ticks are max(0,20*length-15).
Register-only indexing has Y=0, so its address stage is 645
ticks. Symbolic displacements retain the full carry allowance.
ADDI/SUBI use the operand-specific bound instead of the full
705-tick allowance for every immediate. The ordinary compare
and negation estimates also use the verified word model.

The word-memory estimator retains the core-bank availability
at FT0. Initial instruction fetch makes the bank ready at
4950; FT0 starts at 3150 plus the index interval. A single
AC-held indirect word adds 580 ticks; a core-held indirect
word is a separate read occupying the bank for 4700 ticks.
MOVE, ordinary binary E reads, and MOVEM issue the final
request at FT0+0, +480, and +781 respectively. The extra price
is the difference between the resulting core acceptance time
and the direct core acceptance time. This accounts for hidden
EA latency rather than adding the full index cost to every
memory instruction. Division expanders that first load the
divisor use the MOVE path. Word memory arithmetic and register
result SF use the binary path. The address assumptions remain
ordinary aligned local words, nonaliasing, plain one-level
indirect pointers; not arbitrary runtime instruction words.
The byte pointer fetch retains a separate additive outer EA
estimate rather than borrowing a word access schedule.

The wide division expansion now uses upper estimates for the
direct ordinary stack operations in libgcc1.s. The model
allows 37 paired-increment carry wave iterations including
the outgoing carry, and both core/fast stack residence. It
does not price arbitrary stack aliasing, wrap or indirect calls.

| Component | v6 | v7 |
| --- | ---: | ---: |
| PUSHJ | 10870 | 6670 |
| POPJ | 14440 | 10240 |
| PUSH AC | 11250 | 7050 |
| POP AC | 14860 | 10660 |
| FADR AC | 10012 | 12947 |
| FADR core | 13652 | 16587 |
| FSBR AC | 10651 | 13816 |
| FSBR core | 14291 | 17456 |

The floating estimates use the maxima of the expanded,
formula-validated finite domain. They are not certified bounds
for all floating inputs. No floating semantics or target ABI
changes are made. The existing nine-bit byte estimates agree
exactly with the complete fixed-address P/S model envelopes;
v7 generates them from that model with unchanged numeric values.

### Validation

The generated header check and ownership audit pass (686
scripts, zero issues). The standalone C cost model validates
all 262144 possible 18-bit Y values against carry-chain witnesses,
1048576 additional deterministic carry checks, and 12159
memory schedule cases against the independently validated
Python memory reference. The tests are registered manual in
SPECIAL_TESTS.tsv; no new guest instruction samples are claimed.

Private baseline and candidate builds use identical preexisting
native subtraction/signed-division correctness changes, which
are excluded from the GCC pricing commit. The previous v6
private build was reused after verifying matching source files
and baseline binary. This is not a clean-only build. No
installed tool or production emulator was changed.

Both compilers pass 740/740 semantic cells and a second 740/740
profiled sweep, all on AAP. The paired semantic oracle digests,
runtime archive digests, assembly, opcode counts and timing
model identities match. The focused cross-CPU O2/Os compile
comparison passes all 12 pairs (base, PDP-6, KA10, KI10, KS10,
KL10). Debugger breakpoints on the focused PDP-6 O2 probe
observe 18 word-memory helper calls, 68 carry helper calls,
16 SF helper calls, seven wide division helper calls and 14
byte helper calls. This establishes that the new components
are reached, not that every possible pattern consumes them.

| Metric | Baseline v6 | Candidate v7 |
| --- | ---: | ---: |
| Semantic cells | 740 | 740 |
| Summed resident words | 825311 | 825311 |
| Logical ticks | 27648258327 | 27648258327 |
| Summed object words | 391483 | 391483 |
| Instruction intervals | 3950958 | 3950958 |

No additional optimization gain or regression is demonstrated.
The observed timing audit has 740 complete cells, 126 opcodes,
zero unpriced intervals. The cumulative direct measurement
dataset remains 643935; instruction intervals in workloads
are not counted as new direct calibration samples.

During comparison, two existing archive-auditor defects were
fixed separately in testkit commit 6f13e689. The checkpoint's
report field can be a guest report rather than the command log;
the auditor now reads the authoritative cell.log. The p10run
batch protocol returns expectations first, then diagnostic
examine records. The auditor validates the entire ordered
record set but hashes only expected values. Tests check mixed
option ordering, different diagnostic values, missing records,
duplicate indices, malformed records and both checkpoint report
forms. The corrected auditor accepts all 740 profiled pairs.

Evidence: HOME/tmp/gcc-pdp6-price-v7.uNcjQpIb.
Baseline cc1 SHA256:
fe8704cb4549081d24d87405d15bc3e3bfb5f17d883a543a8c52da86e03d1427
Candidate cc1 SHA256:
96f279568ec00189cff228c2b3b2ab42cf194f1548cea42388d1c45142fb6ef5

### Remaining

The strict deployment gate has not been closed. The new scalar
estimates are not full instruction-pattern costs. Still required:
actual pattern-aware both-result and store costs, remaining
nonregister multiword/byte/extract forms and BLT length pricing,
source/assembler and linked-runtime reachability, exceptional
reachable cases, clean-only builds and full deployment testing.
Do not treat identical assembly as an optimization improvement.
Continue PDP-6 before KA10; KCC and AAP remain unchanged.

## Complete pattern profitability

Historical record: 2026-12-03; original checkpoint V8.

Date: 2026-12-03. GCC commit a0924a24; testkit commit a19028f2.

### Complete-pattern costing

GCC 3.2 combine previously accepted recognized legal combinations
without a complete-instruction profitability comparison. The new
optional TARGET_COMBINE_PATTERN_COST hook uses a common raw tick
unit for old and replacement patterns. The original costs are
saved before RTL substitution. After recognition, a replacement
with an ordinary memory result is compared only when all old and
new patterns have supported costs. A strictly higher estimated
cost causes undo_all and rejection. Unsupported shapes preserve
the previous decision. Combinations modifying an additional
instruction are excluded. The hook uses the existing Type 166
speed selection; -Os and other CPU profiles remain unaffected.

The target helper recognizes one SET or two SETs in PARALLEL
with the same value and distinct memory/register destinations.
It prices ordinary register copies, word loads/stores, integer
ADD/SUB/AND/IOR/XOR register operations and M/B results, simple
register immediate addition, AOS/SOS memory results, and ordinary
SF arithmetic including M/B variants. An untied register
destination includes a possible MOVE before reload. Memory
results share one arithmetic and memory cycle, not two expression
prices. Volatile, unaligned, promoted byte-field, explicit AC
address, and unsupported memory forms are excluded. The v7
address/core scheduling helper is reused. The result remains a
nominal scalar estimate; it is not an exact sequence simulation
or a model of register allocation and spills.

New generated prices from the previously validated models:

| Instruction | Memory-only core | Both-result core |
| --- | ---: | ---: |
| AOS | 9685 | 10205 |
| SOS | 9885 | 10405 |
| FADR | 16817 | 17337 |
| FSBR | 17686 | 18206 |
| FMPR | 18352 | 18872 |
| FDVR | 36877 | 37397 |

Integer arithmetic and logic use the existing M/B constants.
Floating prices are finite-domain maxima, not universal bounds.
No additional direct calibration samples were generated.

### Validation

The registered semantic fixture gcc-pdp6-price-pattern-v8.c
covers five integer and four floating arithmetic/logical families
with both memory-only and both-result variants, plus increment
and decrement and neighbor-word preservation. The separate manual
test-gcc-pdp6-pattern-cost-v8.py checks emitted instructions and
actual combine cost events. The PDP-6 O2 dump contains 18 accepted
comparisons, two unknown old costs (AOS/SOS memory-only), and no
rejected comparisons. All nine binary families emitted both M and
B variants. AOS/SOS with a live AC result were not emitted, although
their costs are modeled. Increment/decrement with the updated
value returned still uses a load, arithmetic, store and copies.
Investigate this missed combination as a separate optimization.
The rejection branch has not been exercised by a natural workload.

The focused compile comparison is byte-identical across 12
O2/Os pairs for base, PDP-6, KA10, KI10, KS10 and KL10. The new
cost events occur only for PDP-6 O2 in this matrix. Generator
verification passes; script ownership reports 688 scripts and
zero issues. The focused price test is manual until installation.

The paired private builds use the same preexisting, uncommitted
native subtraction/division correctness changes, excluded from
the pricing commit. Both builds pass 748/748 AAP semantic cells
with complete profiling. The previous 740-cell selection was
extended by eight cells for the new fixture. The paired archive
auditor verifies matching oracle/runtime/model identity, assembly,
opcode counts and timing for every cell.

| Metric | Baseline v7 | Candidate v8 |
| --- | ---: | ---: |
| Semantic passes | 748 | 748 |
| Summed resident words | 832401 | 832401 |
| Logical ticks | 27666216029 | 27666216029 |
| Summed object words | 394373 | 394373 |
| Instruction intervals | 3953150 | 3953150 |

No optimization improvement or regression is demonstrated.
The dynamic audit records 138 observed opcodes and zero unpriced
intervals; direct timing evidence remains 643935 samples.

Evidence: HOME/tmp/gcc-pdp6-price-v8.VIq9xrFi.
Baseline cc1 SHA256:
96f279568ec00189cff228c2b3b2ab42cf194f1548cea42388d1c45142fb6ef5
Candidate cc1 SHA256:
488c35720622b6208373b752f8074bf465610456140175ba2016cf3bb45a9954

### Remaining

Complete the pattern cost domains for remaining byte/extract/store,
nonregister multiword, and length-dependent BLT operations.
Investigate the AOS/SOS live-result missed combination and the
unknown earlier increment/decrement patterns. Continue the
source/assembler/runtime reachability review, exceptional reachable
forms, clean-only builds and full deployment testing. The strict
deployment gate remains open. Installed compiler, KCC and production
emulators remain unchanged. Continue PDP-6 before KA10.

## Local field operations

Historical record: 2026-12-03; original checkpoint V10.

Date: 2026-12-03. GCC commit a730cd84; testkit commit 6cdfe095.
Follows the v8 pattern-cost adapter and v9 live-result preincrement
optimization.

### Model and integration

The Type 166 speed cost adapter now handles explicit SImode
ZERO_EXTRACT and SIGN_EXTRACT expressions, and ZERO_EXTRACT SET
destinations with a word register source. The complete-pattern
combiner helper also admits these supported extraction and insertion
shapes. Unsupported forms return -1 and retain the prior fallback.
The generic binary expression path checks the RTL operand format
before accessing two expression operands.

The generated pdp6-prices-v10.h uses the existing independently
validated ordinary word and byte-domain models. A local POINT
literal resides in core. For a known field width S and left-origin
bit position L, its effective byte pointer position is P=36-L-S.
For the fixed direct literal-pointer paths the cost is
75*P+max(A+75*(S-1),B). The constants distinguish the LDB and DPB
paths and fast AC versus core data. Indexed core estimates use the
measured unit-index components plus a conservative 705-tick carry
allowance, not an exact arbitrary-index byte model. No guest-side
table is introduced.

The special halfword paths use the validated word model: direct
AC halfword load/insert 4831 ticks, core halfword load 8471 and
core halfword store 8216. The existing v7 address/core overlap
estimate is retained. The non-XKL signed extraction and ordinary
width-16 or left-register unsigned sequences include word fetch,
shift and mask costs according to their normal output paths. An
untied register destination includes a MOVE allowance. Reload or
earlier expression lowering can select a shorter sequence.

Scope: explicit word-register fields and ordinary aligned SImode
memory fields with local direct/indexed addresses. Unsupported
metadata-dependent nine-bit left fields, signed right-half fields
with source metadata, promoted packed-byte offsets, unaligned
memory, volatile/side-effecting operands, literal integer addresses
and more complex indirect pointer construction are excluded.
The full simple nine-bit pointer-based model from v7 is unchanged.
This is not a universal model of all bitfield/byte expanders.
Size-oriented and other CPU profiles retain existing behavior.

### Validation

The generated price check revalidates the existing word timing
model and 266400 byte-domain samples. The new semantic fixture
gcc-pdp6-field-price-v10.c checks signed and unsigned 5/7/8/16/18-bit
fields, register, static and indexed sources, updates, sign
extension and adjacent field/object preservation. The focused
O2 assembly uses LDB and DPB literals, halfword moves and signed
shift sequences as expected. All 11 unaffected O2/Os CPU/profile
pairs produce identical assembly. The PDP-6 O2 pair is also
identical.

A debugger observer on the candidate compiler records 57 natural
supported extraction-cost calls while compiling the new O2 fixture.
Seven recognized store patterns were separately evaluated by
calling the complete-pattern hook at final output; all seven
returned the expected model-derived price. These direct diagnostic
calls validate the estimator, not a naturally occurring store
profitability decision. Natural store-cost consumption has not
yet been demonstrated.

Both private compilers pass all 764 profiled semantic cells. The
archive auditor confirms matching semantic oracle, runtime and
timing model identities and identical assembly for all cells.

| Metric | Baseline v9 | Candidate v10 |
| --- | ---: | ---: |
| Semantic passes | 764 | 764 |
| Summed resident words | 844690 | 844690 |
| Logical ticks | 27694379597 | 27694379597 |
| Summed object words | 398262 | 398262 |
| Instruction intervals | 3956669 | 3956669 |

Dynamic timing audit: 764 complete cells, 138 observed opcodes,
zero unpriced intervals. Script ownership: 690 scripts, zero
issues. No additional optimization gain or regression is shown.
No new direct calibration samples were generated.

Evidence: HOME/tmp/gcc-pdp6-fields-v10.AAXoyEre.
Baseline cc1 SHA256:
2e2fad5f3f7309400384e4c75c00e2be9234366e9fc77370e9c73aace9f0c8e7
Candidate cc1 SHA256:
7dabc402e15cab09bc6973e1170cce30e173fee6ac3c1b8f5571836506df41dc

Both builds contain the same preexisting, uncommitted native
subtraction/signed-division fixes, which are excluded from the
v10 GCC commit. Installed compiler and emulator remain unchanged.

### Remaining

Complete the audit of metadata-dependent and indirect byte forms,
natural store-pattern profitability consumption, nonregister
multiword operations, length-dependent BLT pricing and source,
assembler and linked-runtime reachability. Clean-only validation
and deployment remain open. Continue PDP-6 before KA10; compiler
correctness issues take priority.

## Wide memory operands

Historical record: 2026-12-03; original checkpoint V11.

GCC commit 4995c495; testkit commit 5068fe18. Follows v10.

Ordinary aligned local DI/DF memory operands use two independent
word prices with the v7 effective-address overlap model. The second
address uses Y+1 target word, as in the %Z output modifier, rather
than UNITS_PER_WORD storage units. Direct integer AC addresses,
wrap, indirect and volatile forms are excluded. Wide ADD/SUB use
the direct memory arithmetic price when offsettable; materialized
operands use pair load prices. Positive small ADD constants use
the low-limb immediate sequence; larger literals use two core
arithmetic operands. MUL and runtime DIV/MOD admit ordinary memory
and supported constants through a materialization estimate. Small
negative constants retain the existing fallback. The DI/DF memory
move hook includes two word transfers. These are conservative
sequence estimates, not exact dynamic instruction simulations.

The initial pricing-only experiment passed 772 semantic cells
but regressed the new O1 fixture by nine resident/object words
and 47895 ticks. CSE preferred a materialized register pair to
the equivalent memory arithmetic without accounting for eliminated
loads. The early ADD/SUB expander used a strict offsettable test
before allocation, which rejects pseudos. The revised expansion
retains supported nonstrict offsettable references or materializes
only the address. A post-reload peephole folds adjacent word loads
into ADD/SUB when the pair is dead, the memory addresses are adjacent,
the result and temporary registers do not interfere with the address,
and the final DI memory constraint is satisfied. Volatile sources
are excluded. The O1 regression is eliminated; O2 now folds ordinary
direct and simple register-indexed sources. The indexed-displacement
case still needs investigation of the offsettable reload constraint.
The size mode and other CPU profiles retain prior behavior.

The registered gcc-pdp6-wide-memory-v11.c fixture checks memory
ADD/SUB/MUL/DIV/MOD, direct and indexed sources, constants, DI and
DF pair loads/stores and adjacent-object preservation. The initial
debugger observer confirmed 24 natural supported constant ADD cost
calls; the ordinary arithmetic in that first O2 build used register
pairs. No comprehensive direct diagnostic matrix for the new memory
price helpers has been completed. The final focused assembly confirms
four two-load folds. Eleven unaffected O2/Os profile comparisons are
identical across the six CPU profiles.

Both baseline and final candidate pass 772/772 profiled AAP semantic
cells. The paired archive audit confirms matching oracle, runtime
and timing model identities. One cell improves, none regress.

| Metric | Baseline v10 | Final v11 |
| --- | ---: | ---: |
| Resident words | 854053 | 854045 |
| Object words | 402009 | 402001 |
| Logical ticks | 27721807472 | 27721765624 |
| Instruction intervals | 3960366 | 3960358 |

Focused O2 fixture: 1087 to 1079 resident words, 385 to 377
object words, 2716913 to 2675065 ticks, 384 to 376 intervals.
Dynamic coverage: 772 complete cells, 138 opcodes, zero unpriced
intervals. No new direct calibration samples. Existing script
ownership audit passes (690 scripts, zero issues).

Evidence: HOME/tmp/gcc-pdp6-wide-v11.JKQtxwzS.
Baseline cc1 SHA256:
7dabc402e15cab09bc6973e1170cce30e173fee6ac3c1b8f5571836506df41dc
Final candidate cc1 SHA256:
c1ca49858d02382354bc5e8dfbe19a8034d6c54e58d85796002676b0146f5f32

Private builds share the preexisting native arithmetic correctness
edits; those are not staged in the v11 commit. Clean-only validation
and installation remain open. Other unresolved domains include
wide negation, small negative constants, complex memory operands,
BLT length prices, byte metadata and indirect forms, exceptional
instruction cases, source/assembler/runtime reachability, and
natural optimizer consumption of all new estimates. Strict deployment
gate remains open. Continue PDP-6 before KA10.

## Block transfer length

Historical record: 2026-12-03; original checkpoint V12.

GCC commit b5271fd4; testkit commit 69356b25. Follows v11.

The Type 166/161C/162 noninterleaved core model has two 4700-tick
core cycles per copied word. With ordinary core source and destination,
direct or single-index final E, and no interrupts, wrap or AC aliases,
the BLT instruction estimate is 9400*N + overhead. The minimum
overhead is 1880 ticks and the conservative maximum is 3485. The
first core read accepts at 4950..5130; subsequent core requests
arrive before bank release, including worst-case carry and paired
increment propagation. The final write and compare/increment tail
determines the remaining latency. The generated envelope is checked
against 822 direct or unit-indexed core transfer reference cases;
the generator also replays both complete transfer manifests. No
new guest calibration samples are claimed. Setup is separate from
the BLT instruction cost. Direct MOVEI and HRLI prices are 3971 and
4451; SETZM is 8216 ticks.

The aligned builtin memop expander now uses the model for two
limited choices instead of relying solely on a fixed three-word
threshold. Three direct-symbol copy words can use BLT when its
upper estimate beats six scalar instructions, while also reducing
code from six to three words. Four ordinary aligned zero-fill words
can use four SETZM instructions when their conservative estimate
beats the lower BLT estimate including seed and setup. This does
not increase the instruction budget. Other lengths, nonzero fills,
unknown address forms, overlap handling, generic block operations,
size optimization and other CPU profiles retain prior policy.
The native speed policy is active at O0 as well as O1/O2. Static
offset expressions can take a different byte-pointer or library
path before this selector; that path is not repriced here.

The two registered semantic fixtures gcc-pdp6-blt-price-v12.c and
gcc-pdp6-blt-direct-v12.c check threshold-adjacent copies, clears,
nonzero fills, a byte tail and adjacent words. The direct-symbol
fixture demonstrates the three-word BLT and four-SETZM choices;
the pointer fixture demonstrates the four-SETZM choice. The focused
cross-profile comparison of the pointer/offset fixture has eleven
identical unaffected O2/Os pairs across the six CPU profiles.
Both compilers pass 780 profiled cells plus eight profiled cells
in the separate direct-symbol fixture (788 total). Matching oracle,
runtime archive and timing model identities were checked per pair.

| Metric | Baseline v11 | Candidate v12 |
| --- | ---: | ---: |
| Semantic passes | 788 | 788 |
| Summed resident words | 865589 | 865576 |
| Object words | 404769 | 404756 |
| Logical ticks | 27826912341 | 27826774901 |
| Instruction intervals | 3975887 | 3975875 |

Six cells improve in execution ticks, four also improve in size,
and none regress. The native O2 direct-symbol fixture saves three
resident/object words and 25927 ticks; the O2 pointer/offset
fixture saves 12038 ticks with identical size. The 780-cell timing
audit observes 139 numeric opcodes and no unpriced intervals;
the separate eight-cell audit observes 27 opcodes and no unpriced
intervals. Script ownership: 691 scripts, zero issues.

Evidence: HOME/tmp/gcc-pdp6-blt-v12.5lJgQuCg.
Baseline cc1 SHA256:
c1ca49858d02382354bc5e8dfbe19a8034d6c54e58d85796002676b0146f5f32
Candidate cc1 SHA256:
e64da0ba9aa4b07206b056b590108e1883e5758157cc4c45f3941aa24920149b

Private builds share the preexisting native arithmetic correctness
edits; installed compiler and emulators are unchanged. The model
does not yet price every BLT caller, arbitrary addresses, fast-AC
transfer paths, interruptions or overlapping memory-system variants.
Remaining work includes the exceptional and metadata-dependent byte
forms, wide-operation gaps noted in v11, complete reachability and
clean-only validation. The strict deployment gate remains open.

## Reconstructed byte pointers

Historical record: 2026-12-03; original checkpoint V13.

GCC commit 42845cd2; testkit commit e8eed468. Follows v12.

The Type 166 cost adapter distinguishes selected metadata-dependent
QI operations from simple pointer-based transfers. For scalar
COMPONENT_REFs with a register address, the unsigned load and store
output paths reconstruct a local nine-bit pointer in AC0 using HRRZ
and TLO. The rounded in-word selector calculation is now shared by
the estimator and the three existing component output routines.
Unreachable array-offset code inside those scalar-only branches was
removed. Native signed QI extension normally uses LDB followed by
TRNE/ORCMI rather than that reconstruction path; the special PRE_INC
component load instead uses a known literal selector, with sign
extension when required. Ambiguous signed component cases retain
the existing fallback. No new instruction lowering is introduced.

The new generated header derives the direct core-data AC-pointer
components from the existing 266400-sample byte-domain model:

| Instruction | A | B |
| --- | ---: | ---: |
| LDB | 7828 | 8372 |
| DPB | 8403 | 8467 |

For width S and left-origin position L, the transfer cost is
75*(36-L-S)+max(A+75*(S-1),B). Pointer construction is priced
separately. Explicit supported unsigned indirect fields with a
plain core-held containing-word pointer are priced as HRRZ/TLO
plus the known-selector AC-pointer transfer. The ordinary v7
word-read overlap estimate covers the pointer-slot address.
The indexed literal path retains its conservative 705-tick
carry allowance. Direct nine-bit left extracts without ambiguous
metadata or encoded byte pointers are admitted. Promoted packed
parameter loads use the existing packed-parameter position and
signedness predicates to estimate the exact literal selector
sequence. These are conservative local-domain estimates, not a
complete model of arbitrary runtime byte pointers.

The private baseline and candidate pass all 812 AAP profiled
semantic cells. The previous 788-cell selection was extended by
four existing packed-record/parameter/array fixtures (24 cells).
The archive auditor verifies matching oracle, library and timing
model identities. Every paired assembly output is identical.

| Metric | Baseline v12 | Candidate v13 |
| --- | ---: | ---: |
| Semantic passes | 812 | 812 |
| Summed resident words | 886601 | 886601 |
| Object words | 413161 | 413161 |
| Logical ticks | 27962788175 | 27962788175 |
| Instruction intervals | 3995751 | 3995751 |

Debugger observations on the by-value packed parameter and QI
array fixtures record 426 and 736 natural literal-component cost
calls respectively. This includes the previously supported literal
field forms now using the shared helper; it is not evidence that
all new metadata paths are naturally reached. A separate direct
debugger evaluation of the reconstructed-pointer helper checks 316
load/store/width/position cases against the model formula. It does
not establish whole-pattern reachability or complete expansion
latency. One supplementary debugger compilation of the packed
record fixture lacked the testkit include paths; the registered
semantic run of that fixture passed. The generated header check
and script ownership audit pass (692 scripts, zero issues).
Dynamic coverage is 140 opcodes, zero unpriced intervals. No new
guest calibration samples, optimization gains or regressions.

Evidence: HOME/tmp/gcc-pdp6-byte-meta-v13.JL8lvefI.
Baseline cc1 SHA256:
e64da0ba9aa4b07206b056b590108e1883e5758157cc4c45f3941aa24920149b
Candidate cc1 SHA256:
9854ac85e6ac75ed7b10337c243166ab8bb060ba48d9878cbe7acb73ee8585d8

Both private builds share the preexisting native arithmetic
correctness changes, excluded from the pricing commit. Remaining
byte domains include history-dependent array address corrections,
arbitrary encoded selectors, more complex indirect addresses,
scalar spill forms, and natural consumption of reconstructed
pointer and store prices. Other open domains from v11/v12 include
wide negation and constant forms, generic BLT callers, exceptional
instruction cases and source/assembler/runtime reachability.
Clean-only validation and deployment remain open. Installed compiler
and emulators are unchanged. Continue PDP-6 before KA10.

## Wide negation and constants

Historical record: 2026-12-03; original checkpoint V14.

GCC correctness commit 7c8bbd6e; pricing commit d8cc7ea6;
testkit commit bd6db24c. Follows v13.

### Doubleword load correctness

The new wide-negation fixture initially failed at O1 and Os on both
native PDP-6 and portable base. The failure occurred with both the
v13 baseline and the pricing-only v14 compiler. It was not caused
by the new prices. The RTL/reload dumps show a tied DI reload into
AC1/AC2 from memory at 2(AC1). The old split expansion emitted
MOVE 1,2(1) followed by MOVE 2,3(1), destroying the index before
the second read. The correction tests the address dependency while
the operation still represents a single doubleword load. If the
high destination AC is needed by the address, it loads the low word
first and then the high word. The same predicate is used in the
unsplit DI and DF output paths without changing DMOVE targets.
It does not reorder unrelated scalar instructions, introduce an
extra scratch register, or increase the instruction count. The
repaired O1/Os output is MOVE 2,3(1); MOVE 1,2(1).

### Prices

Normalized 71-bit negation is now costed before the generic binary
RTL operand check. Its untied register sequence includes SETCM,
MOVE, two TLZ, SKIPN, ADDI, MOVN, TLNE and TLO. The conservative
sequence estimate is 45119 ticks; a tied destination can be shorter.
Ordinary memory sources include the two word-fetch/address costs.
Small negative constant materialization includes two MOVEI and the
normalized negation estimate (53061 ticks), rather than using a
generic literal-load estimate. Final output can select the shorter
negative constant sequence. Zero pair materialization uses the
model-derived SETZB price of 5096 ticks. Small positive and negative
ADD constants include the conditional carry/borrow path. The native
166 negative immediate sequence uses SUBI; the portable base has a
different carry identity. Runtime division/remainder estimates now
use the pair materialization estimate for constant arguments.
The estimates remain conservative and do not predict reload copies,
dead-limb elimination or every constant-folding decision.

### Validation

The registered gcc-pdp6-wide-neg-v14.c fixture tests register,
memory, indexed and static negation, unsigned wraparound, small
negative arithmetic constants, signed division/remainder, low-limb
carry and neighboring-word preservation. The original 812-cell
selection was extended by eight cells. Baseline and pricing-only
candidate each passed 816/820; the final compiler passes 820/820.
All four recovered cells are from the new fixture: native PDP-6
and portable base, O1 and Os. On the 816 cells that pass in both
baseline and final candidate, every assembly output and measured
metric is identical. Failed executions are excluded from the
performance comparison, not interpreted as faster runs.

| Metric (816 paired successful cells) | Baseline v13 | Final v14 |
| --- | ---: | ---: |
| Resident words | 891707 | 891707 |
| Object words | 415519 | 415519 |
| Logical ticks | 27985005288 | 27985005288 |
| Instruction intervals | 3998847 | 3998847 |

The pricing-only focused cross-profile O2/Os assembly comparison
was identical in all twelve pairs. Debugger observations record 47
natural register NEG cost calls, 18 constant-pair materialization
calls, and 32 constant PLUS cost calls. The memory NEG estimator
was not observed naturally in that focused debugger run. Generated
SETZB price verification and script ownership pass (693 scripts,
zero issues). The final dynamic timing audit records 820 complete
cells, 4001075 intervals, 140 opcodes and zero unpriced intervals.
No additional direct calibration samples or measured optimization
gains are claimed. The DF output correction shares the dependency
predicate; a dedicated DF overlap fixture remains desirable.

Evidence: HOME/tmp/gcc-pdp6-neg-v14.Fpl3puye.
Baseline cc1 SHA256:
9854ac85e6ac75ed7b10337c243166ab8bb060ba48d9878cbe7acb73ee8585d8
Final candidate cc1 SHA256:
bf466cbaa501b0a7c12a9bfcb0a378592a938255bb6b44f625c9fd1f98fc4a66

Both private builds share the preexisting native arithmetic fixes,
excluded from the two new commits. The installed compiler and
emulators remain unchanged. Remaining domains include arbitrary
byte-pointer/address corrections, general BLT callers, exceptional
instruction paths, natural consumption of remaining estimates and
source/assembler/runtime reachability. Clean-only validation and
deployment remain open. Continue PDP-6 before KA10.

## Byte correction sequences

Historical record: 2026-12-03; original checkpoint V15.

GCC commit 01ce031e; testkit commit c98a075b. Follows v14.

### Shared selector decisions

Three existing output decisions are factored into shared helpers:
pdp10_qi_load_fixup_v15 selects the unsigned register-addressed
MOVE/IBP/LDB path; pdp10_qi_store_fixup_v15 computes the fallback
register DPB in-word correction; pdp10_qi_preinc_store_fixup_v15
selects IDPB or an explicit sequence of IBPs followed by DPB.
The original metadata rules and output precedence are retained.
The fallback store helper no longer computes unused word offsets.

The speed cost adapter admits the unsigned register load correction,
metadata-bearing PRE_INC stores, and register stores with an array
COMPONENT_REF and a known logical offset. The latter bypass the
history-dependent literal selection. Other history-dependent store
forms remain on the existing fallback. The existing scalar component
reconstruction and native signed extension estimates retain priority.
No new guest lowering is introduced. Size mode and other CPU profiles
do not use these estimates, although their output uses the same helpers.

The generated v15 header replays the existing 266400 byte samples
and derives the maximum AC-pointer IBP cost (5311 ticks) and
full-width finite-domain LDB/DPB/IDPB envelopes (15863, 15958,
17488 ticks respectively). A MOVE/IBP sequence is priced with its
actual correction count and the maximum per-IBP price. The maxima
over widths 1..36 happen to agree with the prior nine-bit maxima.
These are conservative estimates within the measured address classes,
not certified bounds for arbitrary indirect chains or invalid P/S.

### Validation

The previous 820-cell selection was extended by four existing packed
aggregate and array tests (28 cells). Both private compilers pass
848/848 profiled AAP semantic cells. All pairs have matching oracle,
runtime archive and timing model identities and identical assembly.

| Metric | Baseline v14 | Candidate v15 |
| --- | ---: | ---: |
| Semantic passes | 848 | 848 |
| Resident words | 917777 | 917777 |
| Object words | 424141 | 424141 |
| Logical ticks | 28128852811 | 28128852811 |
| Instruction intervals | 4016178 | 4016178 |

The timing audit observes 142 numeric opcodes and zero unpriced
intervals. Generated header verification passes. Script ownership:
694 scripts, zero issues. No new direct calibration samples, measured
optimization gains or regressions are claimed.

Focused O2 debugger observations on existing packed QI array and
argument-copy fixtures record 772 natural load-selector calls from
the cost helper, all returning the no-correction result. Final output
calls include 15 no-correction unsigned loads, four zero-offset
fallback stores and two ordinary IDPB decisions. These observations
verify shared helper use, not natural consumption of a positive
correction price. A positive correction sequence and its selection
still need targeted validation. The supplemental packed-record
debugger sweep did not reach these helpers. The registered semantic
fixture passes in every selected cell. This is not a complete
source-reachability audit.

Evidence: HOME/tmp/gcc-pdp6-byte-fixup-v15.4VUvRajD.
Baseline cc1 SHA256:
bf466cbaa501b0a7c12a9bfcb0a378592a938255bb6b44f625c9fd1f98fc4a66
Candidate cc1 SHA256:
4a000128fd4142f6f25a3383b71a4920fe2fd2341d6925b75a68d3c817a66e12

Both private builds share the preexisting native arithmetic fixes,
excluded from the v15 commit. Installed compiler and emulators are
unchanged. Remaining work includes the post-reload history-dependent
byte paths, targeted positive correction and natural cost consumption
tests, general BLT callers, exceptional instruction paths, complete
compiler/assembler/runtime reachability, clean-only validation and
deployment. Strict deployment gate remains open.

## History dependent byte deposits

Historical record: 2026-12-03; original checkpoint V16.

GCC commit eb60d8bf. Follows v15.

The final QI store output can use a reconstructed literal POINT
selector if the hard-register history identifies a byte pointer
with folded word adjustments. Otherwise it uses the register
pointer, with MOVE and IBP corrections when metadata requires
them. The final decision depends on information not available to
the early RTL cost hook.

The v16 adapter shares the history-dependent bit-position
calculation with final output and prices the larger of the two
possible sequences for register-addressed metadata-bearing QI
stores. The earlier scalar-component reconstruction and PRE_INC
paths retain priority. Array COMPONENT_REFs bypass the history
path as before. An unreachable array-component branch inside the
history path is removed. No lowering or register-history policy
is otherwise changed. The estimate retains the existing finite
local byte/address-domain assumptions; it is not an upper bound
for arbitrary indirect pointer chains or invalid P/S fields.

### Validation

Both private compilers pass all 848 profiled AAP semantic cells
from the v15 selection. The paired archive audit confirms matching
oracle, library and timing-model identities and identical assembly.

| Metric | Baseline v15 | Candidate v16 |
| --- | ---: | ---: |
| Semantic passes | 848 | 848 |
| Resident words | 917777 | 917777 |
| Object words | 424141 | 424141 |
| Logical ticks | 28128852811 | 28128852811 |
| Instruction intervals | 4016178 | 4016178 |

Dynamic timing coverage: 142 opcodes, zero unpriced intervals.
No additional direct calibration samples, optimization gains or
regressions were demonstrated.

A controlled debugger probe on v15 copied a genuine QI MEM from
the packed-argument-copy fixture and varied its MEM_OFFSET over
-1, 0, 1, 2, 3, 4, 6 and 9. The shared load, fallback store and
PRE_INC selector helpers returned the expected correction counts,
including positive counts 1 through 5. The register-addressed
cost results were consistent with the v15 MOVE/IBP/byte envelopes.
This verifies the selector calculations on controlled RTL, not
natural optimizer consumption of the positive corrections. A
follow-up v16 debugger test was blocked before its results could
be inspected; direct validation of the new history-alternative
estimator remains incomplete. No new testkit fixture is committed
for this iteration. The existing testkit regression selection was
used unchanged.

Evidence: HOME/tmp/gcc-pdp6-byte-history-v16.jUhU5yUA.
Baseline cc1 SHA256:
4a000128fd4142f6f25a3383b71a4920fe2fd2341d6925b75a68d3c817a66e12
Candidate cc1 SHA256:
d54957799f3bb3c8dc529a6e6030706247e10d74ded3f6072eeb360d800cce19

Both builds contain the existing pending native arithmetic fixes,
excluded from the v16 commit. The installed compiler is unchanged.
Remaining work: targeted positive correction and history-alternative
tests, general BLT callers, exceptional instruction forms, natural
optimizer consumption, complete compiler/assembler/runtime
reachability, clean-only validation and deployment. The strict
deployment gate remains open. Continue PDP-6 before KA10.

## Generic aggregate clears

Historical record: 2026-12-03; original checkpoint V17.

GCC commit a9297632; testkit commit 204d101e. Follows v16.

The generic whole-word BLT clear expander now uses the existing
Type 166 small-block policy for ordinary direct or indexed addresses.
It emits scalar clears for profitable blocks of two through four
words. This extends the v12 aligned builtin policy to ordinary
aggregate initialization. Larger blocks and unsupported address
forms retain the original lowering. The speed-dependent selection
does not change other processor profiles or size optimization.

The generic clear expander also rejects negative lengths and handles
a single-word clear without propagating it with BLT. A BLT transfers
at least one word even when the initial destination is past the end;
the seed alone suffices for a one-word clear. This latent problem was
found by inspecting the expander; ordinary single-word initialization
already avoided the affected path in the baseline fixture.

### Validation

The new testkit fixture gcc-pdp6-blt-general-v17.c exercises zero
initialization of one- through five-word aggregates and ordinary
three- and four-word aggregate assignments. Noninlined checks keep
the initialized memory observable. Both private compilers pass all
856 profiled AAP semantic cells, including eight new fixture cells.
Eleven unaffected cross-profile O2/Os assembly comparisons agree.

| Metric | Baseline v16 | Candidate v17 |
| --- | ---: | ---: |
| Semantic passes | 856 | 856 |
| Resident words | 923333 | 923322 |
| Object words | 425497 | 425486 |
| Logical ticks | 28148513709 | 28148380124 |
| Instruction intervals | 4018934 | 4018923 |

Three cells improve, none regress. The native O0 fixture saves nine
resident words and 81517 ticks; O1 saves one word and 25814 ticks;
O2 saves one word and 26254 ticks. The O2 three-word clear changes
from MOVEI/HRLI/SETZM/BLT to three SETZM instructions. The four-word
clear uses four SETZM instructions rather than setup and BLT, with
unchanged instruction count. The five-word clear retains BLT. Dynamic
timing coverage is 142 opcodes, zero unpriced intervals. The script
ownership audit passes (694 scripts, zero issues).

Evidence: HOME/tmp/gcc-pdp6-blt-general-v17.JdxlxLJG.
Baseline cc1 SHA256:
d54957799f3bb3c8dc529a6e6030706247e10d74ded3f6072eeb360d800cce19
Candidate cc1 SHA256:
ed336cebeeba8ab6718242faf7b38f5601e5752bdfde9cec3cd5103e13b98b90

Both private builds share the preexisting native arithmetic changes,
excluded from this commit. No additional direct calibration samples
were generated. Generic block copy, overlap-safe structure return and
callee-save BLT callers were inspected, but their existing policy was
not changed. Mixed fast-AC/core transfers require a separate cost
comparison from core-to-core BLT. Further work includes these remaining
BLT callers, exceptional instruction forms, targeted byte-cost and
optimizer-consumption validation, full source/assembler/runtime
reachability, clean-only validation and deployment. The installed
compiler remains unchanged and the strict deployment gate is open.

## Fast accumulator and core block transfers

Historical record: 2026-12-03; original checkpoint V18.

Testkit commit 200966f9. Follows v17; no GCC source change.

### Callee-save transfer policy

The fixed-stack-slot register save/restore path uses AC0 as a BLT
control word and AC17 as the stack index. On the PDP-6 the scalar
alternative needs one MOVE or MOVEM per register. BLT requires three
instructions including MOVEI and HRLI setup, so its existing threshold
of four consecutive registers saves code words. A three-register BLT
would have equal size and must justify itself on speed.

The new model composes the existing Type 166 word instruction,
full-width effective-address and memory-transfer schedules. The
mixed fast-AC/core path cannot use the core/core BLT envelope:
one side of each transfer is fast AC memory. The model accounts
for core bank availability, full-width index carry delay, compare
and paired increment latency. Setup is included separately.

The three-word comparison admits a conservative proof within this
memory-system model: the BLT minimum is 25047 ticks for save and
27767 for restore; the scalar maximum is respectively 18093 and
25413 ticks. Thus an equal-size three-register BLT cannot win.
For four or more registers BLT saves instruction words. It remains
the appropriate choice under the RAM-first policy even where scalar
MOVEM is faster. This result compares the existing fixed-slot
alternatives only; PUSH/POP frame selection is not changed.

### Measurement and validation

The independent testkit fixture measures the actual instruction
encodings with AC0 control and AC17 indexing, all contiguous spans
of the seven ACs from 010 through 016, six core bases, four offsets,
and two stack count halves. It verifies transferred values, adjacent
guards, and the instruction boundary. An initial fixture error
placed a lower guard at AC17 for a block starting at 020; the guard
is omitted there because AC17 already has an independent check.
The corrected fixture yields 2688 sequence alternatives and 16128
individual instruction intervals, all exactly matching the static
model. Sequence totals sum measured IT0 intervals; these are not
whole-function elapsed measurements or physical hardware timings.

| Registers | Save scalar | Save BLT range | Restore scalar | Restore BLT range |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 5650 | 15802-16357 | 8471 | 18367-18697 |
| 2 | 11300 | 20507-21057 | 16942 | 23762-24127 |
| 3 | 16950 | 25202-25757 | 25413 | 29122-29512 |
| 4 | 22600 | 29927-30457 | 33884 | 34522-34907 |
| 5 | 28250 | 34602-35137 | 42355 | 39857-40257 |
| 6 | 33900 | 39307-39837 | 50826 | 45267-45627 |
| 7 | 39550 | 44002-44532 | 59297 | 50632-50997 |

All values are logical ticks in the sampled domain. The four-word
threshold is retained rather than adding compiler code that always
chooses the same policy. Restores of five or more registers are
faster with BLT in every sample, while saves trade speed for size.
No additional compiler performance gain is claimed.

Replay: misc/compat/test-aap-price-callee-blt-v18.sh (enabled).
Model: tools/derive-pdp6-callee-blt-price-v18.py.
Manifest: manifests/PDP6-CALLEE-BLT-PRICE-20261203-V1.tsv.
Manifest SHA256:
c80ff1f3231c5d82a0758eb7e32f04a470b3bdf778a76f694c6500d392342f45
AAP source revision: 8bb0fea122bb488c17fcf40981e5c52ea04dfe52.
Replay reproduces the manifest byte-for-byte; ownership audit:
696 scripts, zero issues. The initial missing delegated model entry
was corrected. Evidence: HOME/tmp/pdp6-callee-blt-v18.iynsqz3P.

Scope remains an uninterrupted single-bank Type 161C/162 fixture,
ordinary nonwrapping stack slots, no operand aliases or other memory
configurations. Generic structure-return overlap paths and other
block callers remain separate. No new compiler binary was built or
installed; the v17 paired regression result remains the latest.
The outstanding native arithmetic changes were not touched. Remaining
work includes exceptional instruction forms, targeted byte-cost and
optimizer-consumption validation, full source/assembler/runtime
reachability, clean-only validation and deployment. The strict
deployment gate remains open.

## Overlap safe structure returns

Historical record: 2026-12-03; original checkpoint V19.

GCC commits 55cbeeaf (assembler metadata correctness) and 1b787836
(small structure returns); testkit 0f64ed09. Follows v18.

### Compiler correctness

The original v19 paired run selected 864 cells per compiler. Both
passed 856 and failed all eight new structure-return cells. The failure
was not caused by the new copy policy: C declarations with explicit
assembler names passed target-encoded nine-bit strings directly to
host string routines. The leading zero octet produced empty symbols
and collapsed distinct calls into an empty PUSHJ operand. A separate
two-function reproducer confirmed the defect in the baseline.

The C parser now shares the existing host asm-string decoder for
declaration names and file-scope asm, before their consumers. The
decoder diagnoses wide strings and nine-bit characters outside the
host-byte range. Target object string representation is unchanged.
The checked-in C parser was regenerated with Bison 3.8.2. The bare
DAIMOS target uses DAS, which has no GNU assembler APP preprocessing
mode; the target-specific none.h disables both APP markers without
changing the generic GAS configuration. This also addresses the two
file-scope assembly defects recorded in
GCC-LOCAL-RETURN-ADDRESS-20261129-V60O.MD.

The independent gcc-asm-name-v20.c fixture checks distinct aliases,
concatenated and repeated names, initialized data aliases, and a
file-scope assembly function. Eight PDP-6 runtime cells pass. The
registered test-gcc-asm-name-v20.py checks six CPU selections, O2/Os,
all four narrow literal widths (48 compile controls), and four invalid
wide/out-of-range metadata diagnostics. All pass.

### Copy policy

For native Type 166 non-size profiles, the constant whole-word
indirect structure-return expander snapshots up to six source words
in registers before the first destination store. This is safe for
either overlap direction and identical source/destination addresses.
No new guest helper, static storage, or ABI change. The existing
forward BLT/backward word loop remains for larger blocks, -Os, and
other CPU profiles. Negative constant BLT lengths are rejected.
Six values and the destination fit the seven allocatable volatile
ACs after loading, but register allocation can still require a saved
AC while loading. In the six-word O2 example it saves AC10 (one
additional stack word). This is a bounded threshold, not a proof of
optimal allocation or peak stack for all callers.

The overlap test checks ordinary C return plus the actual hidden-result
ABI for five, six, and seven words across every relative offset from
minus the block size to plus the block size, including disjoint ends
and identical addresses; it checks all surrounding guard words.
The structural test confirms O2 loads precede stores for five/six
words and the seven-word and Os fallback remains. All pass.

### Final paired validation

Both private compilers contain the same metadata fixes and the same
pre-existing uncommitted native subtraction/division changes. Only
the candidate contains the v19 copy policy. Final evidence directory:
HOME/tmp/gcc-pdp6-asm-name-v20.wvVZlZC3 (v23 builds and sweeps).

Baseline cc1 SHA256:
7023da3d72dbb1c5de2907f8bf8100fbf6d71e9ba0b4d2e085f22b9bd210e892
Candidate cc1 SHA256:
fbba296d1b4b25376f4756746db2af1d86974ee5bd4dfff043c80fa1cc47be91

872/872 semantic cells passed in each build. Oracle, library, timing
model, and schema identities match. 869 cells have identical assembly
and all four metrics. Three native structure-return cells improved:

| Profile | Resident words before/after | Logical ticks before/after |
| --- | ---: | ---: |
| O0 | 918 / 858 | 550754484 / 543964860 |
| O1 | 789 / 759 | 253727268 / 251838983 |
| O2 | 785 / 757 | 242676969 / 241098588 |

Totals: resident 934610 -> 934492; object 428374 -> 428256;
logical ticks 30959043413 -> 30948787123; intervals
4413858 -> 4412526. No measured regression. These totals aggregate
independent test executions, not a single system's RAM requirement.
The candidate trace has 142 observed opcodes, zero unpriced intervals.
Eleven other O2/Os CPU/profile assembly comparisons are unchanged;
native PDP-6 O2 changes. Ownership audit: 698 scripts, zero issues.
No new direct timing-model samples were needed. The installed compiler
and DAS were not modified. Clean-only validation, exceptional timing
forms, exact source/assembler/runtime reachability, and deployment
remain open. The deployment gate is not ready.

## Scalar unary operations

Historical record: 2026-12-03; original checkpoint V22.

GCC correctness commit 7cc0e5a5; pricing commit 1b498a7a;
testkit e40a813a. Continues the pricing work after v19 and the
intervening checked-arithmetic and software D-format runtime fixes.

### Compiler correctness

The live memory complement pattern SETCMB had its output operands
reversed. For `return (*p = ~*p);` the old output was SETCMB (1),4
instead of SETCMB 4,(1). The assembler accepted the old text but
execution failed. The new unary fixture passed only two of eight
baseline cells; both native and portable O1/O2/Os failed. Changing
the template to the proper accumulator, effective-address order
recovers all six cells. The corrected operand order is confirmed by
compilation for base, PDP-6, KA10, KI10, KS10 and KL10, O2 and Os.
Only PDP-6 execution was tested here.

### Pricing

The generator derive-gcc-pdp6-prices-v22.py validates the existing
ordinary word model against its original and extended manifests,
then derives the following conservative direct-address prices.
No additional timing samples are required.

| Form | NEG | ABS | NOT |
| --- | ---: | ---: | ---: |
| AC operand | 5221 | 5201 | 4831 |
| Core operand, AC result | 9341 | 9321 | 8471 |
| AC operand, core result | 5650 | 5650 | 8216 |
| Core operand, core result | 9086 | 9066 | 8216 |
| Core operand, both results | 9606 | 9586 | 8736 |

NEG uses the maximum carry-wave length attained by zero. ABS has
the longest negative-input path for the sign-bit-only word. The
MOVN/MOVM memory operand paths use the ordinary read schedule;
MOVNM/MOVMM delay their independent core write by the longest
negation path (870/850 ticks). The direct memory write still overlaps
the initial instruction fetch bank cycle. SETCM/SETCAM/SETCMM and
the B forms use the binary fetch/RMW schedule. SETCAB with an AC
operand and both results has a direct core price of 8736, plus a MOVE
allowance if the result is not tied to the source AC.

The scalar unary helper is consumed by the existing RTX-cost and
complete-pattern combine hooks. It accepts SI and SF NEG/ABS,
SI NOT, ordinary aligned memory, and recognized single or both
results. It excludes packed bytes, volatile/side-effecting memory,
known numeric fast-AC aliases and unsupported address forms via the
existing ordinary-pattern address predicate. Untested immediate
or special unary forms retain their previous policy. Size mode and
unselected CPU timing profiles do not use these estimates. No ABI or
runtime change is introduced.

Natural debugger observations in the new O2 fixture include register
and memory expressions for all three operations, NEG/ABS independent
indexed stores, live NEG/ABS/NOT memory results, dead NOT self update,
and the SETCAB register-source both-result alternative. The latter
is rejected in the minimal speed-profile example in favor of SETCA
and MOVEM without an extra copy. This does not establish a general
profitability result. Some modeled forms were not observed in the
focused debugger run.

### Validation

The new gcc-pdp6-unary-v22.c fixture exercises integer and SF unary
operations, memory writeback, live results, zero, signed magnitude
boundary and neighboring-word preservation. Eight profile cells
extend the previous 872-cell suite. The final candidate passes all
880; the baseline passed 874, including the two new O0 cells.
For all 874 paired successful cells, the assembly and all four
metrics are identical, using the same optimized software D-format
archive, oracle, timing model and schema. The recovered six cells
are correctness results, not claimed optimization gains.

| Metric (874 paired successful cells) | Baseline | Candidate |
| --- | ---: | ---: |
| Resident words | 931786 | 931786 |
| Object words | 429064 | 429064 |
| Logical ticks | 24692812611 | 24692812611 |
| Intervals | 3505020 | 3505020 |

Final timing coverage: 880 complete cells, 3505996 intervals,
148 observed opcodes, zero unpriced intervals. The generated header
check passes; script ownership is complete (701 scripts, zero issues).
No new measured optimization gain is claimed.

Evidence: HOME/tmp/gcc-pdp6-unary-v22.SKndExTn.
Baseline cc1 SHA256:
704a524d559cfa5153883930249848d3051940b4b3abe517976c7de500524df3
Candidate cc1 SHA256:
b0a194e16394a17d262bfbf0c165699ad37a1ca5739ac1b89070b11115fea0e8
Shared libgcc SHA256:
afeb6d6357e2065027fe1ca3e975f3f62fa657d31551ad524c72b57f516679c9

The existing uncommitted native subtraction/division corrections
were present in both private compiler builds and are deliberately
excluded from these commits. Clean-only validation, full source and
runtime reachability, remaining variable shifts and exceptional
forms remain open. No installed tools or DAIMOS source were changed.
Deployment remains NOT READY.

## Variable shifts and rotations

Historical record: 2026-12-03; original checkpoint V23.

GCC correctness e2690fa6; pricing b4d20c0d; testkit 5c7be3d4.
Follows v22. Existing native arithmetic worktree changes are not
included in these commits.

### Correctness

The original 71-bit logical-right-shift variable-count sequence
packed the two words, shifted them, and unpacked the low word. At
count zero this cleared the copied sign in the low word of a negative
bit pattern. The new sequence restores it using TLNE/TLO, including
the indexed-displacement alternative. Positive logical right counts
have a clear result sign, so the extra TLO is skipped. Constant
positive-count sequences remain unchanged. The length attribute
accounts for the two added instruction words.

Packing the low AC before reading a shift count in that same AC
also produced an incorrect result. For example, a union exposing the
low word of a 71-bit value allowed LSH 2,1; LSHC 1,0(2) for a shift
by the original low word. Earlyclobber constraints prevent that
overlap in the variable paired packing patterns and narrow shifts
that write their destination before reading their count. Additional
copies can be necessary during allocation.

The right-count patterns accepted a memory operand as an indirect
address word even when it held a negative integer, whose I/X fields
can be set. A source expression x >> -*p with a negative integer at
p naturally produced LSH 1,@(2), or the corresponding ASH/LSHC/ASHC.
The right-count constraints now require a nonzero index AC or a
constant. This also applies to the right-rotate patterns. Ordinary
nonnegative left counts retain their indirect alternatives.

Indexed rotation displacement canonicalization was incorrect:
reducing the displacement modulo 36 or 72 is not equivalent to
reducing the complete effective count, which wraps in the hardware
count field. A source rotation by n+512 emitted ROT 1,010(2), even
when n+512 was a valid count. Indexed ROT/ROTC output now preserves
the original displacement. Standalone constant rotation retains
short-direction canonicalization.

### Timing integration

derive-gcc-pdp6-prices-v23.py checks all 24576 existing shift-full
measurements, including six opcodes, every signed effective count
-256..255, two word/pair patterns and four address forms. The
ordinary model is 4650 (word) or 5550 (pair) plus 75*abs(count),
plus effective-address timing. Direct unknown-count maxima are
23850 and 24750 ticks. A register index adds 645, indexed constant
offset uses the existing carry bound, and ordinary direct/indexed
core-indirect count fetch adds 4700 within the single-bank fixture.
The expression estimator accounts for generic right-count negation,
memory materialization, pair copies and packing/sign restoration.
Already-negated right-count RTL does not pay for another negation.
These are conservative scalar estimates, not an allocation or
whole-sequence latency proof. The full hardware count domain avoids
assuming a particular source-language count distribution.

The new estimator is used for ordinary nonconstant SI/DI shifts
and rotations, excluding 71-bit pair rotates and 72-bit arithmetic
right shift expansion. Existing constant prices and size-mode
heuristics remain unchanged. Explicit UNSPEC hardware shift forms,
volatile or unsupported count addresses, narrow RTL and special
count constructions remain outside this extension. Natural debugger
calls confirmed register and indexed-count expressions, encoded
negative-count forms, and both word and pair operations. The focused
debugger run did not independently demonstrate natural consumption
of every supported memory-count estimate.

### Validation

gcc-pdp6-shift-v23.c uses host-integer reference words for all 71
defined wide counts across three bit patterns, and all 36 defined
word counts across three patterns. The patterns include mixed bits,
negative sign and all-ones; this is not exhaustive over operand
values. It checks logical left/right, arithmetic right, memory
counts, displaced counts including unsigned wrap to zero, negative
count memory, count/value alias, and defined scalar rotations,
including the displacement-512 case. Both physical words of the
71-bit result are checked. All eight original focused cells failed
on the zero-count representation defect. The expanded fixture
passes all eight corrected-only and pricing-enabled cells. The
final candidate additionally passes six focused SIMH executions:
PDP-6, KA10, KI10 at O2 and Os, in 71-bit mode.

The corrected-only and pricing-enabled compilers each pass all
888 selected AAP semantic cells. All 888 have identical assembly,
resident and object words, ticks, and instruction intervals in
the pricing-only comparison. The same optimized D-format libgcc
archive, oracle, timing model and schema are used throughout.

| Metric | Corrected only | Corrected and priced |
| --- | ---: | ---: |
| Resident words | 965035 | 965035 |
| Object words | 454963 | 454963 |
| Logical ticks | 29845642732 | 29845642732 |
| Instruction intervals | 4189624 | 4189624 |

The mandatory correctness changes do have a measured cost relative
to the previous compiler, over the previous 880 passing cells:

| Metric | Previous | Corrected |
| --- | ---: | ---: |
| Resident words | 936246 | 936318 |
| Object words | 430374 | 430446 |
| Logical ticks | 24700229595 | 24737695954 |
| Instruction intervals | 3505996 | 3513982 |

Three cells improve, seventeen grow and slow down, and 860 are
unchanged. The net increase is 72 resident words summed across
independent cells and 37466359 ticks. The sign restoration and
correct constraints are required even when an existing test only
exercises nonzero counts. No measured improvement from pricing is
claimed. Further elimination of the sign restoration would require
proof of a nonzero logical-right count, not removal of correctness.

Final coverage: 888 complete cells, 4189624 intervals, 148 opcodes,
zero unpriced intervals. Header generator passes; script ownership
702 scripts, zero issues.

Evidence: HOME/tmp/gcc-pdp6-shift-v23.OHZBF9hI.
Previous cc1 SHA256:
b0a194e16394a17d262bfbf0c165699ad37a1ca5739ac1b89070b11115fea0e8
Corrected-only cc1 SHA256:
72646df86551497ff8c3495dac162ce6de11e9025ed94eec3f46c40a56a735f0
Pricing-enabled cc1 SHA256:
8d782340f15d14601f41a2e9ae1b2c1475ca37c15af5e8deb750ef99bc684847
Shared libgcc SHA256:
afeb6d6357e2065027fe1ca3e975f3f62fa657d31551ad524c72b57f516679c9

Explanatory comments in the MD shift section were added after the
validated build, without changing its executable templates. Further
72-bit ABI execution tests, complete exceptional/UNSPEC pricing,
source/assembler/runtime reachability, and clean-source validation
are still required. No installation or push; DAIMOS source unchanged.
Deployment remains NOT READY.

## Raw shift counts and full width pairs

Historical record: 2026-12-03; original checkpoint V24.

GCC d6f68afc; testkit d53cb758. Continues v23.

### Raw shift count encoding

Type 166 effective addresses select the signed shift count using the
18-bit address sign and the lowest eight bits. The intervening nine
bits do not contribute. The count is (E & 0377) minus 0400 if the
address sign bit 0400000 is set. In particular E=0400 selects zero,
whereas E=0400000 selects -256. Decoding the contiguous low nine bits
would be incorrect. This is confirmed by the AAP Type 166 implementation
and by a new independent result and timing probe.

misc/compat/test-aap-price-shift-alias-v24.c checks six shift opcodes,
all 512 effective signed counts, four middle-bit patterns and direct
or indexed addressing (index one). The 24576 cases all pass both
the existing independent one-bit result oracle and IT0 timing equation.
The middle patterns are 0, 0400, 0125400 and 0377400. This extends the
canonical count coverage from v23, not all possible raw addresses,
operand patterns, flags or memory configurations. The registered shell
test builds the probe without modifying the production emulator.

### GCC consumers

The RTX_COSTS UNSPEC case now calls the existing speed cost hook before
its old fallback. The new helper distinguishes explicit hardware
shift operations from normalized language-level 71-bit arithmetic.
Supported forms are UNSPEC_REAL_ASHIFT in SI or 71-bit DI,
UNSPEC_LSHC in 71-bit DI, and constant UNSPEC_ASHC in 72-bit DI.
Immediate raw counts are decoded as above; register and supported
indexed counts use the established effective-count bound and address
carry price. Two possible MOVE instructions are allowed for a pair
copy. Unknown or general indirect UNSPEC counts retain the old policy:
their I/X fields cannot be bounded from the operand alone.

Ordinary constant full-width DI logical shifts and rotations use the
paired shift equation, with shorter-direction canonicalization for
standalone rotations. Full-width arithmetic right shifts have separate
expansions; their explicit ASHC subexpressions are now priced, but the
generic arithmetic-right expression is not assigned a single raw
instruction price. No new instruction templates, ABI or runtime changes.
Size-mode and other CPU timing policies are unchanged.

Natural debugger instrumentation of the 72-bit O2 fixture observes
raw ASHC prices for counts -36 through -69, ten calls each (340 calls).
Natural consumption of all other supported raw variants has not been
established by that focused run. No new performance gain is claimed.

### Full-width shift correctness

tools/test-gcc-shift72-v24.py constructs physical two-word inputs and
outputs using host unbounded integers. It explicitly selects the
nondefault -mlong-long-72bit ABI. Five bit patterns include positive,
negative, all-ones, sign-only and low-bit-only values. Every count
0..71 is checked for variable and constant logical shifts and signed
arithmetic right shift; rotations in both directions use counts 1..71
to avoid a C shift by the type width. Both result words are checked.
There are 2870 result checks per configuration.

Both baseline and candidate pass all 20 configurations: portable base
and native PDP-6 on AAP, native PDP-6 on SIMH, KA10 and KI10 on SIMH,
each at O0/O1/O2/Os. All 20 pairs have identical assembly. This validates
the shift subset of the full-width ABI, not its arithmetic runtime,
calling conventions for arbitrary functions, or checked arithmetic.

### Ordinary regression and performance

Both builds pass all 888 selected PDP-6 AAP semantic cells, with
identical assembly, oracle, runtime archive, model, schema and all
four measured metrics. The candidate profile has 148 observed opcodes,
zero unpriced intervals. Script ownership: 704 scripts, zero issues.

| Metric | Baseline | Candidate |
| --- | ---: | ---: |
| Resident words | 965035 | 965035 |
| Object words | 454963 | 454963 |
| Logical ticks | 29845642732 | 29845642732 |
| Instruction intervals | 4189624 | 4189624 |

Evidence: HOME/tmp/gcc-pdp6-shift72-v24.GgHGAC1b (final build and
ordinary profile use suffix v25). Baseline full-width oracle evidence:
HOME/tmp/gcc-shift72-v24.6xnbi28t; candidate oracle evidence:
HOME/tmp/gcc-shift72-v24.wft9c5f6.

Baseline cc1 SHA256:
8d782340f15d14601f41a2e9ae1b2c1475ca37c15af5e8deb750ef99bc684847
Candidate cc1 SHA256:
0089b424905382e859554f109465bbc2424809502748cac030a2632131051fc6
Shared libgcc SHA256:
afeb6d6357e2065027fe1ca3e975f3f62fa657d31551ad524c72b57f516679c9

Both compilers still include the outstanding native subtraction and
division changes, excluded from these commits. The v23 sign restoration
is retained: no safe nonzero-count proof was implemented. The remaining
narrow and exceptional RTL forms, full source/assembler/runtime
reachability, other 72-bit ABI operations and clean-source validation
are still open. Installed tools and DAIMOS source remain unchanged.
Deployment remains NOT READY.

## Halfword shifts

Historical record: 2026-12-03; original checkpoint V25.

GCC 48340391; testkit 45b46b73. Continues v24.

### Scope and implementation

Although C promotes short operands to word precision, the generic
signed field extraction path can generate HImode ASHIFT and ASHIFTRT
RTL. The private narrow shift templates operate on the right half of
a 36-bit accumulator. ASH_left_hi and LSH_right_hi emit HRRZ followed
by LSH; ASH_right_hi emits HRRE followed by ASH. The preparation does
not require the destination to be tied to the source accumulator.

The new pdp10_pdp6_half_shift_ticks_v25 helper estimates only the
three supported HImode shift expressions, using the existing 4831-tick
halfword load bound and the v24 raw word shift model. Defined constant
counts have absolute magnitude at most 17, including the already
negated machine encoding for right shifts. A variable register count
uses the measured full effective-count bound plus indexing; a generic
right shift includes the possible count-negation instruction. Memory
counts and other count constructions retain the old policy. Unrelated
HImode expressions, size-mode and other CPU profiles are unchanged.
No instruction template or runtime change is required.

An initial RTL dump of the new narrow-shift probe confirms HImode
shifts in the extraction path. Natural debugger instrumentation at O2
records six accepted ASHIFT prices of 9706 ticks (three positions)
and six accepted ASHIFTRT prices of 9781 ticks (four positions).
Other observed HImode expressions (MEM, MULT, UDIV) are rejected by
the new helper. This run does not demonstrate natural consumption of
the variable-count or logical-right halfword estimates.

### Validation

The new gcc-pdp6-narrow-shift-v25.c fixture compares target operations
against host-integer reference values. Nine patterns, including the
signed halfword extrema, alternating bits, zero and one, are combined
with each count 0 through 17. Seven checks per combination cover
unsigned left and right shifts, signed right shift, signed and unsigned
13-bit fields, signed 11-bit fields and a narrow signed shift sequence.
The 162 rows give 1134 reference checks per execution. C promotion is
part of the exercised path; the test does not claim exhaustive
execution of every private HImode RTL alternative.

All eight focused baseline and candidate configurations pass (native
PDP-6 and portable base at O0/O1/O2/Os). The final candidate also
passes six focused SIMH executions on PDP-6, KA10 and KI10 at O2/Os.
No compiler correctness defect was reproduced in these tests.

The full comparison reuses the 888 archived v24 baseline cells and
the eight new baseline cells. All 896 candidate semantic cells pass.
All paired assembly, oracle, runtime archive, model, schema and four
measured metrics are identical. No new performance gain or regression.

| Metric | Baseline | Candidate |
| --- | ---: | ---: |
| Resident words | 982152 | 982152 |
| Object words | 467880 | 467880 |
| Logical ticks | 31027136480 | 31027136480 |
| Instruction intervals | 4352600 | 4352600 |

Coverage: 148 observed opcodes, zero unpriced intervals. Script
ownership: 704 scripts, zero issues.

Evidence: HOME/tmp/gcc-pdp6-narrow-v25.8ii2j9Wi.
Baseline cc1 SHA256:
0089b424905382e859554f109465bbc2424809502748cac030a2632131051fc6
Candidate cc1 SHA256:
3690e00991051f92a718674125cd65acf6306a18f3965f00d5bf6978c772a65b
Shared libgcc SHA256:
afeb6d6357e2065027fe1ca3e975f3f62fa657d31551ad524c72b57f516679c9

### Remaining work

The outstanding native subtraction/division worktree changes are
unchanged and were present in both private compiler builds. The
v23 sign restoration remains necessary without a proven nonzero
count. Remaining exceptional RTL, the other 72-bit ABI operations,
source/assembler/runtime reachability and clean-source validation
are still open. Installed tools and DAIMOS source remain unchanged.
Deployment remains NOT READY.

## Floating scale

Historical record: 2026-12-03; original checkpoint V26.

GCC 05f143bf; testkit bdffc856. Continues v25.

### Scope and implementation

FSC adjusts the floating exponent using the Type 166 exponent
calculation path, not the ordinary shift loop. The generator
derive-gcc-pdp6-prices-v26.py validates all 12288 existing FSC
measurements against the 4851-tick base and the effective-address
equation. The measured domain covers exponents 1, 128 and 254,
both signs, every effective scale count -256..255, and four ordinary
address forms. This is a sampled normalized-operand model, not an
exhaustive certification of every floating representation or state.

The GCC UNSPEC dispatch now recognizes SF UNSPEC_FSC with two
operands and a register value. The actual immediate K alternative
uses 4851 ticks; a nonzero index register adds 645 ticks, for a
5496-tick estimate. Other operand constructions retain the old
policy. DF scaling is not assigned the SF price. The price describes
the tied instruction, not a guarantee of no allocation copies.
No instruction template or runtime change. Size mode and other CPU
profiles remain unchanged. No new direct timing samples required.

Natural O2 instrumentation of the new fixture records 48 accepted
FSC price requests, covering both 4851 and 5496 ticks.

### Validation

The new gcc-pdp6-fsc-v26.c fixture constructs raw SF words and
host-generated exponent results. It checks both signs, two fractions
per sign, three exponents, selected positive/negative/zero scales
and count aliases separated by 512, with in-range expected results.
128 rows, six checks per row (768 reference comparisons per run).
All eight focused baseline and candidate configurations pass on
PDP-6 AAP, native and portable base at O0/O1/O2/Os. No compiler
correctness defect was reproduced in this fixture. Exceptional
floating representations and flags are not independently validated
by the new compiler-level fixture.

The full comparison reuses the 896 archived v25 baseline cells and
the eight new baseline cells. All 904 candidate cells pass. All
paired assembly, oracle, runtime archive, model, schema and measured
metrics match. No performance gain or regression is claimed.

| Metric | Baseline | Candidate |
| --- | ---: | ---: |
| Resident words | 992445 | 992445 |
| Object words | 473973 | 473973 |
| Logical ticks | 31795633434 | 31795633434 |
| Instruction intervals | 4448882 | 4448882 |

Final coverage: 149 observed opcodes, zero unpriced intervals.
Header generator passes; script ownership 705 scripts, zero issues.

Evidence: HOME/tmp/gcc-pdp6-fsc-v26.PeZs3T6A.
Baseline cc1 SHA256:
3690e00991051f92a718674125cd65acf6306a18f3965f00d5bf6978c772a65b
Candidate cc1 SHA256:
d57ccc34102c7f0861c4af4d83093baaeefb8107f5b7b269ebd0d078d4d8502a
Shared libgcc SHA256:
afeb6d6357e2065027fe1ca3e975f3f62fa657d31551ad524c72b57f516679c9

### Remaining work

The outstanding native subtraction/division worktree changes remain
unchanged and were present in both private compiler builds. Other
exceptional RTL and cost consumers, source/assembler/runtime
reachability, other 72-bit ABI operations and clean-source validation
are still open. Installed tools and DAIMOS source remain unchanged.
Deployment remains NOT READY.

## Integer conversion

Historical record: 2026-12-03; original checkpoint V28.

GCC correctness 810c98cd, pricing bc12e190; testkit f8403d81.
Closes the extension-proof and conversion-price work deferred in v27.

### Correctness

The final-output zero_extended_p and sign_extended_p routines could
overstate leading-bit bounds. The AND mask count was off by one; the
IOR proof counted more sign copies than the forced leading ones.
Mask runs were subtracted from the remaining requirement as though
successive masks added their lengths. A narrow SUBREG did not prove
physical upper bits, and the old QI MEM bound assumed only six bits.
The UNSPEC_ADDRESS boolean result also did not respect the requested
width. These defects could remove necessary conversion instructions.

The replacement follows actual local register definitions, not
REG_EQUAL notes, with bounded recursion. It stops at control flow,
assembly, calls, unknown/partial register writes and the implicit
scratch AC0. It distinguishes forced leading zeros, copies of the
sign bit, mask-preserved runs and actual right shifts. A mask never
adds its leading run to the operand's run. Narrow register MOVE
copies the physical accumulator; an ordinary unsigned QI load
accounts for nine possible data bits. Unproven SUBREG and address
forms remain unknown. The sign_extendsi TRNE/ORCMI alternative is
restricted to retained widths of at most 18 bits, which fit the
immediate fields. These are conservative local proofs, not a
general dataflow or all-output-template verification.

The expanded test also exposed a separate exact32 cast defect:
expand_expr returned the operand unchanged when both source and
destination had SImode, even though their integer precisions
differed. Same-mode runtime integral conversions now normalize
the source when widening and the result when its declared precision
is narrower than the 36-bit container. This preserves narrowing
and signedness changes across a later wider cast. Initializer and
pointer conversion policies are unchanged.

### Pricing

The speed hook now recognizes exact-width UNSPEC_ZERO_EXTEND,
UNSPEC_SIGN_EXTEND and UNSPEC_TRUNCATE on ordinary word registers,
and the ordinary QI/HI register extension/truncation forms. It uses
the existing validated ordinary word and shift constants. The full
sequence is priced before allocation, not an assumed successful
late proof or an arbitrary register history. For exact signed
extension the bound is two shifts, 2*(4650+75*n), where n is the
number of extended bits. ANDI is 4451 ticks, TLZ 5150, ordinary
HRRZ/HRRE/HRR 4831, and indexed HRRZI is 5096 (4451+645).
Register truncation is routed through RTX_COSTS; existing byte-memory
prices and unknown-form fallbacks remain. No new timing calibration
or runtime change. Size-mode and other CPU pricing policies remain.

### Validation

gcc-pdp6-extension-v28.c tests exact signed and unsigned 6, 7, 8,
9, 16, 18 and 32-bit conversions, including boundary values,
one-extra-bit masks, full retained masks and upper-one masks.
Nine inputs, six forms per width: 378 independent host-integer
reference comparisons per run. All eight original AAP configurations
fail, O0 at check 5 and the other optimization levels at check 33.
The extension-proof-only repair reaches check 329 (exact32), which
fails in all eight. Adding the same-mode conversion correction
recovers all eight configurations. Both corrected-only and pricing
builds pass all 920 selected native/base PDP-6 AAP semantic cells.
The final candidate also passes six SIMH runs, PDP-6, KA10 and KI10
at O2/Os. No exhaustive proof of every exact-type expression or
natural consumption of every cost alternative is claimed.

The correctness-only comparison across the previous 912 successful
cells has 122 changed assembly/metric cells. Resident/object words
improve in 42 cells and grow in 72; ticks improve in 46 and increase
in 76. The net costs are accepted for correctness; conservative
proofs may retain some instructions that a stronger proof could
eliminate. Optional recovery is not a completion requirement.

| Metric (912 paired cells) | Previous | Corrected |
| --- | ---: | ---: |
| Resident words | 1016243 | 1016459 |
| Object words | 493571 | 493787 |
| Logical ticks | 32029633364 | 32033921565 |
| Instruction intervals | 4479486 | 4480514 |

The pricing-only comparison has identical assembly and all four
metrics in all 920 cells, with the same oracle, archive, schema and
timing model. No performance gain or new pricing regression.

| Metric (920 paired cells) | Corrected only | Priced |
| --- | ---: | ---: |
| Resident words | 1047869 | 1047869 |
| Object words | 520997 | 520997 |
| Logical ticks | 32295759261 | 32295759261 |
| Instruction intervals | 4516882 | 4516882 |

Coverage: 149 observed opcodes, zero unpriced intervals. Script
ownership: 705 scripts, zero issues.

Evidence: HOME/tmp/gcc-pdp6-extension-v28.3pyTDU2P.
Corrected-only cc1 SHA256:
95dc2ff98cccf66be66a9f68b0aeed06bdf122c8b35718ca8714de51d55db012
Pricing-enabled cc1 SHA256:
6919734005d7bfb06545cad4e348d56e88b1f25b3ef4e8d7c7064e836ef27738
Shared libgcc SHA256:
afeb6d6357e2065027fe1ca3e975f3f62fa657d31551ad524c72b57f516679c9

### Completion gate

The outstanding native subtraction/division changes remain unchanged
in the private builds, outside these commits. Next consolidate all
remaining price/consumer gaps and source/assembler/runtime reachability,
instead of continuing optional individual optimizations. The remaining
72-bit arithmetic/runtime and clean-source validation are still open.
No installed tools or DAIMOS source changed; no push. Deployment
remains NOT READY.

## Allocation and address ranking

Historical record: 2026-12-03; original checkpoint V33.

GCC 830cd75c. Continues the consolidated cost-consumer audit after
the native runtime archive review in v32.

### Accepted register-move pricing

REGISTER_MOVE_COST uses units of one register move, not the four-unit
RTX_COSTS scale. Ordinary SI/SF and QI/HI register copies remain one
unit. The Type 166 uses two physical MOVE instructions for DI/DF
copies, including overlap-safe copies. The new
pdp10_register_move_cost_v33 returns two for those pair modes under
the existing Type 166 speed-profile gate. Size mode, other CPU
profiles, and other modes retain the previous value. Existing measured
word and pair MEMORY_MOVE_COST estimates remain unchanged; packed
QI/HI memory operands and spill representations are not assumed equal.
No emitted instruction template is changed. The generic reload fast
path for hard-register copies also recognizes cost two; ordinary DI/DF
register copies are valid, and the full selected suite passes.

Natural debugger instrumentation of the combined trial at O2 on
gcc-pdp6-shift-v23.c observes 52 DI requests and four DF requests
returning two; SI and SF requests return one. This includes allocator
table initialization, not 56 executed pair copies.

### Address ranking experiment (rejected)

CSE's address_cost wrapper compares small integer ranks and returns
1000 for invalid addresses. Raw timing ticks cannot be used directly.
The disabled loop address-cost comparison does not provide an active
consumer. The experiment retained the positive direct-address rank
one and used 1+ceil(index_ticks*4/4351) for ordinary nonzero-index
forms, reusing the v7 known-Y carry bound. An indexed register has
645 ticks of address work; the maximum unknown-Y bound is 1350.
The resulting ranks were two and three. The old policy ranks REG and
PLUS equally at two. Arbitrary indirect chains, byte-pointer history,
and final operand request cannot be determined from the address-only
hook, so they retained their previous ranks in the trial.

Instrumentation observes 520 PLUS requests returning three, 412 REG
requests returning two, and direct CONST/SYMBOL_REF returning one.
The new cost distinction was actually consumed; it was not a dead
hook. However, the combined trial increased resident words by 109
and ticks by 81952916 (about 0.254 percent), with 38 changed cells.
Two cells shrink and 27 grow; five improve in ticks and 25 worsen.
The register-only trial isolates the effect: its assembly and measured
metrics are identical to the baseline in all 920 cells. Therefore the
additional address ranking caused the observed regression in the
combined trial. The local timing equation itself is not invalidated.
An address-only rank ignores the cost of retaining or computing an
equivalent address register and its impact on register pressure and
other instructions. No claim is made that every changed cell has that
specific cause. The original CSE ranking is retained as a deliberate
policy, not a new correctness workaround. Detailed EA prices remain
in the instruction-level model; no optional CSE retuning is required
for this milestone.

### Paired validation

Both trial builds pass all 920 selected native/base PDP-6 AAP semantic
cells. Comparison uses the archived v28 baseline and the corrected
v31 private libgcc. The earlier v30/v31 archive changes do not affect
the selected baseline images (no modified member extracted there).
The comparison checks the same oracle, libc archive, timing model and
schema. The accepted register-only trial retains identical assembly
and all four metrics. No improvement or new correctness defect is
claimed. The combined address experiment is not committed.

| Metric | Baseline | Combined trial | Accepted register-only |
| --- | ---: | ---: | ---: |
| Semantic passes | 920 | 920 | 920 |
| Resident words | 1047869 | 1047978 | 1047869 |
| Object words | 520997 | 521106 | 520997 |
| Logical ticks | 32295759261 | 32377712177 | 32295759261 |
| Instruction intervals | 4516882 | 4533623 | 4516882 |

Accepted coverage: 149 observed opcodes, zero unpriced intervals.
The accepted compiler source matches the private register-only build.
Existing testkit fixtures were reused; no new tests are claimed.

Evidence: HOME/tmp/gcc-pdp6-consumers-v33.Luc1vfoy.
Combined cc1 SHA256:
f0231c9b02d6b783f04f08e3eea618de39cd5fb49f597644d45439489fecf765
Accepted cc1 SHA256:
81fa31a8886a3f68a43dfa7ec3510e8905a36db89a5e2d73767a6192433df5e3
Private libgcc SHA256:
c367541f8cc17ebcdacc3ad1c2c5870f16d040252c98103e40dd389ebcf00c3c

### Completion scope

Register-move policy corrected; retain the measured-regression-tested
address heuristic. Remaining comparison and exceptional RTL costs,
72-bit arithmetic/runtime validation, native arithmetic integration,
and final source/assembler/runtime reachability review remain open.
The unrelated outstanding native arithmetic changes were preserved.
No clean build, installation, push or DAIMOS source change.
Deployment remains NOT READY.

## Boolean results and normalization

Historical record: 2026-12-03; original checkpoint V34.

GCC 3caca23b; testkit c840d622. Continues v33.

### Ordinary Boolean result costs

The Type 166 speed hook now recognizes SI Boolean-result comparisons
of ordinary SI/SF register operands, zero, and supported memory
operands. The result must be SImode and the outer RTL code SET.
Only EQ, NE, LT, LE, GT and GE are accepted; unsigned composite,
wide and branch comparisons retain their existing policy. A branch
does not have the same cost as a Boolean-result materialization.
BRANCH_COST remains a generic dimensionless heuristic.

The new generator checks the existing ordinary word timing manifests
and derives the nominal component prices from the verified model:

| Component | Ticks |
| --- | ---: |
| CAM AC (full carry bound) | 6080 |
| CAM core (full carry bound) | 9720 |
| SKIP AC (nonzero result AC) | 5315 |
| SKIP core (nonzero result AC) | 9435 |
| TDZA AC | 5530 |
| MOVEI | 3971 |

CAM/SKIP followed by TDZA/MOVEI executes one of the latter two
instructions, not both. The price uses the more expensive TDZA
path; NE against zero uses SKIPE and the MOVEI allowance instead.
Memory forms reuse the existing guarded request-aware address
model. These are conservative ordinary sequence estimates, not
prediction of every final allocation, skip combination or branch.

### Explicit register-only operations

The new UNSPEC dispatcher prices POINTER_INTEGER (one MOVE allowance,
possibly eliminated), MULSI_LOW, TRNE_TLO and TLNE_TLZA_TLO (one test
and at most one modifying test instruction), and native-byte register
truncation (MOVE allowance plus ANDI). It checks the register modes,
operand count and immediate width where relevant. These operations
reuse the existing word timing constants. Native-byte memory forms
with unknown pointer provenance, composite address expressions
that could select ADDI or MOVEI, and other unsupported RTL retain
their existing policy. No instruction template is changed. Size
mode and other CPU profiles remain unchanged.

Natural O2 instrumentation of the new comparison fixture observes
112 accepted EQ price requests with nominal costs 10845 and 11610.
The targeted probes of comparison, multiply, wide multiply and
packed conversion fixtures did not observe a positive call to the
new explicit register-only UNSPEC handler. Its estimates are based
on the inspected templates and validated component prices; natural
consumption of each alternative is not established by this milestone.

### Validation

gcc-pdp6-compare-v34.c exercises signed 36-bit values at sign and
halfword boundaries, register comparisons, values loaded from
volatile memory, and SF comparisons against zero and other values.
Each of 201 host-generated expected result masks represents six
comparison results. All eight native/base O0/O1/O2/Os baseline
and candidate configurations pass. The fixture does not establish
that every comparison uses a direct memory operand in final RTL.

All 928 candidate cells pass. All 920 prior cells and eight new
baseline cells match their corresponding candidate assembly,
oracle, library, timing model, schema and measured metrics exactly.
No additional performance gain or regression is claimed. No new
compiler correctness defect was reproduced.

| Metric (928 paired cells) | Baseline | Candidate |
| --- | ---: | ---: |
| Resident words | 1068707 | 1068707 |
| Object words | 537635 | 537635 |
| Logical ticks | 32660098081 | 32660098081 |
| Instruction intervals | 4570348 | 4570348 |

Coverage: 150 observed opcodes, zero unpriced intervals. Header
generator passes; script ownership 710 scripts, zero issues.

Evidence: HOME/tmp/gcc-pdp6-compare-v34.khZNfIQU.
Candidate cc1 SHA256:
7b0af7592b64ca9f8aff7f2529e3cf67c1bd5e035a7c1a9d232b267c8666e10f
Private libgcc SHA256:
c367541f8cc17ebcdacc3ad1c2c5870f16d040252c98103e40dd389ebcf00c3c

### Remaining deployment work

The ordinary comparison cost integration is complete within the
specified domain. Other exceptional RTL retains fallback policy;
its classification and any necessary context-specific pricing must
be reviewed in the final consumer audit. Do not equate complete
observed instruction prices with complete optimizer hook coverage.
Remaining 72-bit arithmetic/runtime validation, native arithmetic
integration, clean builds and final reachability/regression checks
remain mandatory. The outstanding native arithmetic changes were
preserved. No production installation, push or DAIMOS source change.
Deployment remains NOT READY.

## Raw 72 bit arithmetic

Historical record: 2026-12-04; original checkpoint V41.

GCC correctness 9a7014ea, pricing 8c751337; testkit 91ea5485.
Continues v40, retaining its tagged runtime libraries and ABI checks.

### Pricing

The Type 166 speed hook distinguishes raw 72-bit DI arithmetic from
native 71-bit arithmetic. Size policy and other CPU profiles are unchanged.
The prices reuse verified component timings; they are conservative nominal
sequence estimates rather than measured mean execution times.

| Register-operand operation | Nominal ticks |
| --- | ---: |
| NEG | 20688 |
| MINUS | 42389 |
| MULT | 265760 |
| UDIV | 10604171 |
| UMOD | 10612873 |
| DIV | 10725657 |
| MOD | 10734359 |

Subtraction accounts for complement, ADD carry and high-word SUB.
Multiplication accounts for three MUL operations and the PDP-6 minimum
signed multiplicand special case. Division models the v36 restoring
loop, 72 iterations, call-site copies, saved AC10..12, and signed or
remainder wrappers. Ordinary memory forms are guarded and include
materialization where required. Raw subtraction checks offsettability.
Positive non-power-of-two constant divisors can receive the general
runtime price. Powers of two, negative or CONST_DOUBLE divisors retain
the existing policy rather than mispricing specialized lowering.
Multiplication by -1 can receive the negate price. Other constant
multiplications retain their existing policy.

Natural O2 instrumentation of the initial candidate observed register
requests for NEG, MINUS, MULT, DIV, MOD, UDIV and UMOD. Their prices are
unchanged in the final candidate. The raw PLUS requests retained their
existing fallback. Positive natural memory-form consumption was not
established. Raw ASHIFTRT, remaining exceptional UNSPEC and comparison
forms, and DF runtime costs remain open. No runtime storage or instruction
changes are introduced by pricing alone.

### Correctness fixes

The new constant-arithmetic fixture initially failed compilation in all
20 configurations, with both v40 and the initial pricing candidate.
Signed division by -2^35 reached expand_divmod with no generated quotient
(compare/add patterns unavailable for raw DI) and passed a null RTL
operand to expand_unop/protect_from_queue. The power-of-two path now
checks the quotient and uses the existing normal division expansion when
necessary. The host-width guard also prevents an invalid host shift
when testing the signed minimum for a wider target mode.

After that correction, the eight AAP configurations exposed a separate
failure in the signed power-of-two bias sequence (-1 / 2). The JCRY0
branch entered a literal-pool AOJA with a relative target that did not
return to the following caller instruction. The raw bias template now
uses an inline JCRY0/JRST/ADDI continuation. Its declared length is six
instructions instead of four; this is a correctness-required change,
not a pricing optimization. Both corrections are committed separately
from the price adapter.

### Validation

The new fixture uses independent Python integer oracles for the high and
low physical words, 20 input pairs, and 49 constant operations. It checks
980 results per configuration, including +/-128, +/-2^35, powers of two,
limb/sign boundaries and large constants. Undefined signed minimum/-1
is excluded. It verifies the actual tagged raw runtime and independently
replays linked images. Five CPU/backend combinations run at O0/O1/O2/Os:
base tuned for PDP-6 on AAP, native PDP-6 on AAP and SIMH, KA10 on SIMH,
and KI10 on SIMH.

| Final validation | Result |
| --- | --- |
| Constant arithmetic, correction-only | 20/20; 19600 checks |
| Constant arithmetic, corrected and priced | 20/20; 19600 checks |
| Existing raw arithmetic | 20/20 |
| Existing raw division | 20/20 |
| Existing raw checked runtime | 960/960 |
| Focused native/base AAP division, modulo, trap and shift matrix | 248/248 |
| Testkit script ownership | 717 scripts; zero issues |

All 20 correction-only vs priced constant-test DXR pairs are identical.
All 1000 final existing raw-test DXR pairs are identical to v40. Thus
these fixtures demonstrate price-hook reachability and no code-generation
regression, but no measured speed or resident-size gain from pricing.
The full native matrix has not been rerun in v41.

Evidence: $HOME/tmp/gcc-pdp6-raw-cost-v41.AaGkSMVh (private build and
prefixes, logs, GDB traces, paired comparisons, native-focus-v41-aap-v1).
The v40 private installed prefix was not changed; its build tree was
reused. Candidate and correction-only cc1 SHA256 respectively:

```
418284829cb3bd80baf1cddb2e66c07bb51a6a81f505f8713212eaae469ebb4a
77162d46c21be0fbcfaebc7dfe9734132aa5d52674b04571c5f3c49eb37be222
```

The raw and native libgcc archives are unchanged from v40. Raw SHA256:
22c483271e67d64a05227412088595fb11981dc31f93c01df06a3f89e5e8409d.
Existing pending native arithmetic changes remain uncommitted; no DAIMOS
source change, production installation or push. Deployment is not ready.

## Software D format and raw shifts

Historical record: 2026-12-04; original checkpoint V42.

GCC c7f5263b; testkit 3363ef3a, runner correction f6dc5d57.
Continues v41. Existing private tagged native and raw runtime archives
are unchanged; no production installation.

### Software D-format call estimates

The new test-gcc-pdp6-df-cost-v42.py uses the v21 exact rational D-format
oracle and the v30 direct-call ABI harness. Each sample calls one real
archive entry with canonical normalized operands or zero and an in-range
expected result. Both physical words, callee-saved ACs and SP are checked.
Independent archive extraction, relocation replay and entry verification
check each linked image. A separate matched control replaces the helper
with two literal MOVEs of the expected result and POPJ. Subtract the
control program's total logical ticks and add the nominal component
prices of two core MOVEs (8471 each), direct POPJ (10240) and PUSHJ (6670).
This cancels the common harness approximately; these are sampled call
estimates, not exact isolated instruction intervals or certified bounds.
All complete opcode histogram counts and costs reconcile with the total.

| Operation | Samples per ABI | Minimum ticks | Maximum ticks |
| --- | ---: | ---: | ---: |
| ADD | 56 | 2441677 | 12619002 |
| SUB | 56 | 2440143 | 12617534 |
| MUL | 56 | 270307 | 3726543 |
| DIV | 55 | 240710 | 9109156 |
| NEG | 34 | 1006855 | 2990496 |

514/514 exact call/control pairs pass, 1028 guest executions per sampling
run. The two ABI sample sets, including control and call totals, match
exactly. Division by zero and noncanonical operands are outside this
oracle. The test samples alignment deltas through 100, cancellation,
zero, signs, limb boundaries, normalization and seeded random values.
The generated pdp6-prices-v42.h takes each sample maximum; the final
repeat with --check passed. These prices depend on the current runtime
implementation and must be regenerated when the routines change.

The speed hook accepts DF NEG/PLUS/MINUS/MULT/DIV with register or guarded
ordinary memory inputs, and a DF constant second operand, and adds a
conservative argument/result copy allowance. Hardware DF and G format,
other CPU profiles and size mode remain excluded. It deliberately does
not assign universal costs for comparison, conversion or exceptional DF
paths. Natural O2 requests were observed for DF PLUS (120 positive calls
per ABI at 12645108 ticks) and DIV (24 at 9135262 per ABI; 36 unsupported
requests per ABI fall back). Natural consumption of every other DF form
is not established by this probe.

### Raw integer arithmetic right shifts and bias

Raw DI ASHIFTRT 0..35 uses LSHC, a sign test and fill; counts 36 and 71
have separate word operations. Counts 37..70 use ASHC with magnitude
n-1. Variable counts use sign-mask generation and four XORs around LSHC,
with the existing ordinary count-address classifier. The v41 raw
UNSPEC_DIVDI_BIAS now has a nominal register/immediate estimate for
its corrected inline carry continuation. Native shift prices are not
changed. Natural O2 raw shift instrumentation observed 20 accepted
CONST_INT requests (20328 ticks) and six REG requests (70268 ticks).
The bias hook's positive natural use is not separately established.

### Regression and runner correction

Both fresh v41 and v42 private builds pass the 928-cell v34 native/base
AAP matrix, with matching library hashes, timing model and assembly.
All linked DXR images match byte-for-byte. The resident and object totals
aggregate separate programs, not a simultaneous RAM requirement.

| Metric | Baseline | Candidate |
| --- | ---: | ---: |
| Resident words | 1068707 | 1068707 |
| Object words | 537635 | 537635 |
| Ticks | 32660098081 | 32660098081 |
| Intervals | 4570348 | 4570348 |

150 observed opcodes, zero unpriced intervals. The 24 compiled DF cells
(native/base AAP, native SIMH, both ABIs, O0/O1/O2/Os) pass 257 exact
results per cell on each build; all five actual archive helpers are
verified by independent link replay. The 20 raw-shift cells per build
pass 2870 checks each. The 20 final raw constant-arithmetic cells pass
980 checks each and match v41. All 992 paired DXR images are identical.
No code-size or execution-time improvement from pricing is claimed.

The native sweep exposed a runner bug: run-tests.py passed execution_name
(the shortened, hashed form for long source names) to p10run but looked
for safe_name + .report.txt. For 612 of 928 cells per matrix the recorded
report therefore referred to cell.log. All actual p10run reports existed.
The independent v42 comparison derives the exact execution name, checks
uniqueness, successful HALT, matching archives and full profile totals;
original checkpoints are preserved. The runner now uses one run_name
for invocation, report, timeout classification and profile output.
The host accounting suite covers short and long names, success and SIMH
wall-timeout cases. A fresh eight-cell AAP long-name fixture passes and
records the actual reports. Test ownership: 718 scripts, zero issues.

### Evidence and gate

HOME/tmp/gcc-pdp6-df-cost-v42.x7ZNsknB (build, private prefix, native
matrix and comparison logs, GDB traces, paired test logs and report-path
validation). Final sampled records:
HOME/tmp/gcc-pdp6-df-cost-v42.vhjkwnyq/df-price-samples-v42.json
SHA256 04ca75ceaa200ba6f7c60eabb388ab2695ba5b924172d16796d8a15da7de2d77.
Model 33c65aac396d2b00949e34906201e53764a90eca5f1edbf8d2542101bd367593.
Candidate cc1 SHA256:
ec9a933713db2a7216028988d188f108cb8bab9697797652872c0e07428feebd.
Native libgcc SHA256:
19530da99b094812ae06e192b66f52219eecbc296b9055a11e8795e2cc754e3b.
Raw libgcc SHA256:
22c483271e67d64a05227412088595fb11981dc31f93c01df06a3f89e5e8409d.

Further optional runtime optimization: examine whether direct canonical
D-format negation can avoid pulling in the large add/sub member; compare
full representation and rounding contracts before accepting. Exponent
alignment/normalization is another expensive path. Remaining composite
comparison and exceptional RTL classification, native arithmetic commit,
reachability audit and comprehensive clean-source deployment gate remain
open. Pending native arithmetic edits are unchanged, no DAIMOS source
modification, physical hardware test, production installation or push.
Deployment NOT READY.

## Current overlap-copy and minus-one multiply selection (2026-12-28)

The historical copy policy above is superseded for optimized early
local CPUs: the native non-size Type 166 snapshot limit remains six;
generic early local optimized profiles use five; size-optimized
Type 166 and KA10 profiles can use six. The six-word case may still
save a callee-preserved AC. The seven-word and larger fallback uses
one unsigned modular address difference test rather than two unsigned
address comparisons. For valid non-wrapping source ranges, the
backward loop is safe when that difference is below the block's word
count, including equality of the two addresses. The disjoint or
lower-destination case uses forward BLT. No extra storage or guest
helper is involved.

The word multiply expander recognizes the canonical integer minus one
as NEG; the existing MOVN instruction is valid for the modular 36-bit
result, including the unsigned high-bit edge. This does not substitute
IMUL for the full-width modular multiplier on arbitrary operands.
The existing semantic low-product vectors and structure return guards
were replayed with matching profiles. Detailed measured before/after
results, remaining Policy gaps and qualification scope are recorded
in GCC-OPTIMIZATION-QUALITY-REPAIRS.MD.
