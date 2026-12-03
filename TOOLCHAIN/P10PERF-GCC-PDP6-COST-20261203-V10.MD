# GCC PDP-6 execution-price adapter v10: local field operations

Date: 2026-12-03. GCC commit a730cd84; testkit commit 6cdfe095.
Follows the v8 pattern-cost adapter and v9 live-result preincrement
optimization.

## Model and integration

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

## Validation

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

## Remaining

Complete the audit of metadata-dependent and indirect byte forms,
natural store-pattern profitability consumption, nonregister
multiword operations, length-dependent BLT pricing and source,
assembler and linked-runtime reachability. Clean-only validation
and deployment remain open. Continue PDP-6 before KA10; compiler
correctness issues take priority.
