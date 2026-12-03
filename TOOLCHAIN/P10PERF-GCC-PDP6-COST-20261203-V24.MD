# GCC PDP-6 execution-price adapter v24: raw shifts and full-width pairs

GCC d6f68afc; testkit d53cb758. Continues v23.

## Raw shift count encoding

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

## GCC consumers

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

## Full-width shift correctness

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

## Ordinary regression and performance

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
