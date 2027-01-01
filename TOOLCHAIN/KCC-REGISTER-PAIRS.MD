# KCC paired accumulator allocation

KCC 604b70e protects live incoming ABI accumulators when widening a
virtual register and when finding a neighboring accumulator for a pair.
Pair-heavy integer division, remainder and unsigned multiplication now
use the same preserved-argument admission decision as double-word
expressions. It also corrects the default host make target and the
const declarations of memory-copy functions in the target header.

The previous installed KCC (625e37a checkout) failed REGSiX native PDP-6
literal selection at fixture exit 96. The corrected host compiler
passes the entire REGSiX PDP-6 suite, including glob boundary controls.
GCC/KCC direct mixed ABI and 3/4-word aggregate stack ABI tests pass;
GCC/KCC native SED, HEAD and REALPATH also pass on PDP-6. The legacy
induction script's static ADDI shape check is not satisfied by either
compiler; baseline and candidate PDP-6 induction assembly are identical.
No runtime result from that blocked script is claimed. The candidate
was installed in the explicit PDP10_PREFIX on DevSpace2. Broad compiler
matrix and native self-host qualification remain open.

Evidence: `$HOME/tmp/dsh-consolidation.1zKEgofH` on DevSpace2.
