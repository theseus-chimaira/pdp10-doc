# PDP-6 GCC Phase G intermediate lowering reachability v370/v371

2026-12-08. Frozen v361 source and generated definitions. Wrap the
104 existing lowering generators in a private generated-emitter
observer: original bodies and nested calls retained, return null or
nonnull logged. Reuse recorded canonical host build and link commands;
replace only the emitter object in a private backend archive. Check
actual driver selection. No production compiler or source changes.

All 1354 translation units replayed: 924 natural, 130 lowering, 300
floating. 1342 assembly files exactly identical. Twelve initially
rejected annotated assemblies differ in nondeterministic host fields
in CONST_DOUBLE comments. Normalize only the second decimal/hex field
of those comment records; require all other text identical. Independently
assemble both outputs with historical -c invocation; every affected
DOBJ equals its v364 qualified root. All executable output matches.
No target defect or new ordinary guest execution.

| Generator kind | Existing | Observed nonnull | Unobserved |
|---|---:|---:|---:|
| Expand | 82 | 60 | 22 |
| Peephole2 | 21 | 8 | 13 |
| Insn and split | 1 | 0 | 1 |
| Total | 104 | 68 | 36 |

938441 returned calls, nine null returns (null does not itself imply
failure). 4086 verified artifacts. Preserve exact per-generator counts,
source identities, existing profile guard states and unobserved IDs.
An observed return establishes bounded reachability, not all operand
contexts or correctness; unobserved does not establish unreachability.
No new classification or G6/G7 closure. Next review the residual 36
using targeted witnesses or source/guard dispositions.

Manifest PDP6-GCC-PHASE-G-LOWERING-REACH-20261208-V371.json.
SHA256 56a9964e40e528d0c8b318b6f4a18bc8716df7da40717f3e07178317e79d9fce.
Evidence HOME/tmp/gcc-phase-g-lowering-reach-v370.vt4uOghe.
