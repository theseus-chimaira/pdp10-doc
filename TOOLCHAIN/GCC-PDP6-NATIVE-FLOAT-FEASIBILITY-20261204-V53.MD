# PDP-6 native floating-point feasibility and integration prerequisites v53

## Scope and evidence

GCC 677ce4cb (compiler implementation 6744f602), KCC a4d8d2b,
AAP apr.c, SIMH kx10_cpu.c and the existing Type 166 floating
normalization research were reviewed. This is a feasibility study,
not an implementation or a new floating-point acceptance test.
Physical hardware is excluded from all verification requirements.

The current -mpdp6-float switch is a warning-only placeholder;
TARGET_PDP6_FLOAT and TARGET_ANY_FLOAT do not select machine patterns.
SF add/subtract/multiply/divide patterns already use FADR/FSBR/FMPR/FDVR.
Current DF operations on PDP-6 use integer-only D-format helpers;
KI10up selects native DF instructions. GCC real.c pdp10toe,
etopdp10, topdp10 and pdp10negate encode 27/62-bit precision and
copied sign in the low D-format word. The current representation is
not the Type 166 native long floating continuation. KCC's simdfop
and outdmovn likewise use portable D-format helpers; older long-op
optimization comments alone do not establish native double support.

AAP IR_FP_REM selects the long result AC pair. SIMH explicitly
has PDP6-specific MQ output handling, distinct from later CPUs.
These are candidate implementation references, not proof of a
complete native double arithmetic sequence. Establish the exact
long-word layout, effective precision and normalization/rounding
contract from DEC F-67 and independent emulator/oracle checks first.
The ordinary single-word timing models and DEC-derived normalization
oracle are reusable. Prior work documents nonideal rounding paths:
negative 1/7 FDVR, for example, produces 601333333334 in the Type 166
model rather than ideal 601333333333. See P10PERF-PDP6-PRICE-FP166-
20261203-V1.MD and P10PERF-PDP6-PRICE-FPADD-20261203-V1.MD.

## Proposed optional mode

Retain current D-format by default. Specify native storage, precision,
exponent limits and C type properties before enabling the switch.
Guard the native mode by processor, reject incompatible option
combinations. Separate constant conversion and arithmetic folding
from ordinary D-format behavior; account for comparisons, initializers,
conversions, negation, static data, varargs and return/register ABI.
Use native long instructions only after proving how their AC pair
results combine into full double operations. Measure code size and
nominal time against existing software helpers, including call overhead.
Build separate compatible runtime and formatter variants where double
representation matters; native71/raw72 remains an independent integer
ABI axis. Extend ABI enforcement and archive selection without silently
mixing incompatible floating layouts. Check neutral assembly objects,
shared KCC/DAIMOS interfaces and legacy untagged object policy.

Engineering estimate (not a time commitment): representation/ABI 1-2
days, constants/folding 2-4, lowering 2-4, runtime/conversions 2-4,
ABI enforcement 1-2, emulator/oracle agreement 2-5, costs 1-3,
qualification 2-4. Total 13-28 development days. Scope depends on
whether long native arithmetic demonstrates a real RAM/speed advantage.
Begin with instruction probes and an independent format oracle before
changing the compiler. If native long arithmetic is not advantageous,
reconsider the scope rather than force a new ABI.

## Reachability scope and estimate

Existing bounded audit covers 1324 fixed forms, 32 exceptional RTL
declarations, 4493020 observed intervals and 928 reconstructed images.
A source-complete supported-domain audit should inventory active
patterns and alternatives, compiler output functions, assembler
rewrites and linked runtime members; classify operand/address domains,
price each reachable class and test boundaries with independent
formulas. Estimate 2-4 days for inventory, 3-6 for operand/address
classes and rewrites, 3-6 for exceptional/alias/outcome domains.
These estimates overlap some of the existing infrastructure and
require an actual prototype to refine. Universal proof of every
compiler sequence is a research problem, not an integration gate.
Do not enumerate all possible 36-bit values or arbitrary inline ASM.

## Mandatory pre-KA10 work

1. Verify signed DIV/MOD memory-divisor cost selection and fix if wrong.
2. Revalidate exact host DAS provenance after c48ba8e, with targeted tests.
3. Review exceptional RTL fallbacks in the supported finite domain.
4. Benchmark shared libc routines against scalar alternatives.
5. Verify the four-word BLT crossover in resident words and modeled ticks.

No new full PDP-6 GCC/KCC sweep. Native floating mode is a separate
feasibility/implementation decision, not implicitly enabled here.
Gen2 native KCC is closed by the Dec 3 169/169 report; all six changed
compiler C files in a4d8d2b encode identically to staged Gen2 sources.
The native Make recipe commands are identical; directory dependency
semantics and comments differ. No new native compiler source change
has been established. See DAIMOS/PROJECT-STATE.MD.
