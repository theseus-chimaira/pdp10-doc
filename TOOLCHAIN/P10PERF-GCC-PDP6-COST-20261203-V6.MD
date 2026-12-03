# GCC PDP-6 execution-price adapter v6

Date: 2026-12-03. GCC commits 81ff8fa5 and 3818a4bd;
testkit commit be9955ab.

## Memory access pricing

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

## Compiler correctness: unfinished fastcall ABI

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

## Validation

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

## Inventory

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

## Remaining

Complete the source-derived reachability/form gate, including
dynamic mnemonic/assembler rewrites, reachable runtime objects,
nonregister multiword arithmetic, remaining byte/extract and
store forms, and floating add/subtract static pricing. Do not
equate whole-SET price availability with proven optimization
use. Complete deployment validation before proceeding to KA10.
KCC and production emulator remain unchanged.
