# KCC v62a: canonical D-format arithmetic on early processors

Based on KCC 01fe517 (v61z). This changes runtime arithmetic, not
floating constant evaluation.

## Representation and defect

The portable double representation uses two native 36-bit words:
one sign, an eight-bit biased exponent, and a 62-bit fraction.
The continuation word repeats the sign bit. The complete negative
encoding is formed by 71-bit two's complement before copying the sign.
The old PDP-6 FADL/FSBL/FMPL/FDVL path did not implement this
representation. The old KA10 helpers explicitly discarded the
continuation word. A double operation must consume both words.

For PDP-6, KA10, base and portable PDP-10 profiles, emit calls to the
versioned compiler-owned integer-only helpers. Native KI10/KS10
DFAD/DFSB/DFMP/DFDV remain unchanged. Mark simulated operations as
multi-instruction in oneinstr(). Preserve both original operands
when the destination overlaps the private helper argument registers.
Save scratch AC10..14 at the generated call site; the helper saves
AC1..7 and leaves AC15/16 intact. Return the result in AC10/11.
Native DAIMOS KCC selects canonical D-format constants even for
early CPU profiles. Hosted binary64 conversion is unchanged.

## Implementation and memory

Four separately assembled archive members:
- kccrt-dfcore-v62a.s: common unpack, normalize/round, pack, return.
- kccrt-dfadd-v62a.s: add and subtract; three guard/sticky bits.
- kccrt-dfmul-v62a.s: exact 124-bit product from four positive MULs.
- kccrt-dfdiv-v62a.s: 62 quotient iterations and exact final remainder.

Round to nearest, ties to even, for normalized representable inputs
and results. Exact zero is canonicalized. No writable global storage.
The range-error and division-by-zero behavior and processor flags are
not a defined or tested contract of this implementation. Native
hardware rounding modes on KI10/KS10 are not changed.

Assembled text words: common 90, add/subtract 95, multiply 72,
divide 66; full set 323 words, versus 1901 for the corrected
experimental C implementation. One operation selects only its member
plus the 90-word core. The C prototype and initial assembly variants
are retained in the evidence directory, not in the source tree.
The final assembly corrects a subtraction normalization branch;
the C prototype required a third guard bit for subtraction near a
normalization boundary. Independent rational tests verify the result.

Native ccout object text 7447 -> 7278; ccoututil 318 -> 314;
cc 3797 -> 3797. Total -173 words, data/BSS unchanged. These are
cross-compiled object sizes, not linked native compiler totals.
Additional runtime code, call-site instructions and stack usage
are necessary for correctness; the private helper call saves five
caller words and seven helper words, plus return PCs (up to 14 words
at the deepest unpack call). No net RAM or performance improvement
over the incorrect legacy arithmetic is claimed.

The versioned helper symbols prevent accidentally satisfying new
references with obsolete implementations. Keep old runtime members
available to historical compilers. Add the new members to the
existing native FP36 archive (stable installation path needed by
DAIMOS staging). A direct dlink probe confirms selective linking:
add/subtract plus common core only. The native phase executables
were not rebuilt or installed; native self-hosting is not verified.

## Validation

Independent Fraction-based oracle: 1281 representable add, subtract,
multiply and divide cases on each of PDP-6, KA10, KI10, KS10
(5124 simulator checks), including sign, cancellation, tie boundaries,
random operands, AC preservation and stack restoration. Earlier
PDP-6 prototype oracle: 635 cases.

C-level regression kcc-df-full-arithmetic-v62a.c: baseline 8/22,
candidate 22/22. Both operands, low continuation, exact cancellation,
compound assignment and live argument/address behavior are tested.
Existing focused 78-cell suite: 67 pass, 11 pre-existing 990127-2.c
optimized failures. KCPP/KCC1 identity and unoptimized complete
KPT4/KIR1/KPCODE2 identity pass. Both optimized and unoptimized full
split-phase outputs execute on PDP-6. Existing 27-bit float transport
guard passes. Both mixed KCC/GCC direct ABI checks pass.
The replacement early-CPU helper policy passes 18/18 cells; five
obsolete historical policy rows requiring the incorrect native long
FP instructions or old helpers are retired, their source retained.
The no-long-FP policy now includes native PDP-6.

The 416-cell historical runtime replay is unchanged (325 pass,
79 run_fail, 12 timeout), all 91 failure identities identical.
The 1042-cell historical compilation/recovery replay is unchanged
(892 pass, 84 compile_fail, 66 run_fail), all 150 failure identities
identical. No original runtime oracle was modified.

## Remaining floating constant precision defect

990127-2.c still fails in optimized configurations. The hosted lexer,
AST constants, pseudocode and KIR/KPCODE double transport use host
binary64 (53 significant bits). Native D-format needs 62.
An exact target-format constant representation, parsing and arithmetic
evaluation are needed; simply disabling folding or rounding the runtime
down to the host precision is not a correct repair. Keep the existing
failure identity. The software runtime provides a validated basis
for a subsequent target-precision implementation.

Evidence: HOME/tmp/kcc-softdf-v62a.9C2owh.

The 850-cell FP guard replay with the original policy selection:
baseline 810 pass, 18 compile_only, 14 run_fail, 8 policy_fail;
candidate 820 pass, 18 compile_only, zero run_fail, 12 policy_fail.
Exactly 14 arithmetic and two obsolete-long-op policy failures
removed. Six new policy failures refer solely to the retired
pdp10_double_helpers_required.c symbol contract; the replacement
policy passes 18/18. Six pre-existing double-store-forward noopt
policy failures remain. No new semantic failure.
After replacing the six retired portable-policy cells with the
18 new policy cells, the combined selected guard result is
862 cells: 838 pass, 18 compile_only, 6 policy_fail.

KCC 80ce667; testkit 38aba827.
Installed compiler and four versioned runtime fragments, plus
updated FP36 native bootstrap archive via install-v62a/local.tar.gz.
Previous compiler and archive backed up in the same directory.
SHA256:
992ca7ca2d202c81365d14e681534d5243f12263b5f8042a15df3c1ce33494b7  /home/theseus/cross/bin/kcc
e9160eb854e49a33d7676c75778298284e6c218812a7c1bda0b21ff1bee77d66  /home/theseus/tmp/kcc-softdf-v62a.9C2owh/install-v62a/local.tar.gz
8ea4f219e2094b67945533646f5068ac623d59d3adf4c8d6f10f70899eea6e92  /home/theseus/cross/lib/kcc/bootstrap/runtime/fp36-conversions-v1750.a
