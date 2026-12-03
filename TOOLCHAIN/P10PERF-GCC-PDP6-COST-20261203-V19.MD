# PDP-6 GCC v19: overlap-safe small structure returns

GCC commits 55cbeeaf (assembler metadata correctness) and 1b787836
(small structure returns); testkit 0f64ed09. Follows v18.

## Compiler correctness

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

## Copy policy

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

## Final paired validation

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
