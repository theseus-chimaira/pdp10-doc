# GCC PDP-6 runtime stored-word provenance (G4b1, v165)

## Method and result

The v164 retained assembly inputs are replayed with an instrumented
private host DAS copy, built from the exact selected DAS source.
No production assembler source or executable is modified. Trace
records identify actual pass-2 instruction emissions, data directives,
padding, literal pool emissions, and optimizer replacements.
Each replacement must target a previously emitted instruction.
All stored output positions are accounted for exactly once before
replacements; final traced word values equal actual object words.
The strict-base (-B) reassembly of every member produces identical
object bytes, including relocation and symbol records. All original
assembler mode flags retained.

263 instances, 150 distinct object identities, 20 archive hashes
inherited from v164. Two independent complete trace runs produce
byte-identical manifests. The private source and binary identities,
assembly and object identities, and trace hashes are recorded.

| Stored TEXT classification | Words |
|---|---:|
| Instruction emissions | 19021 |
| Literal pool | 377 |
| Inline data | 328 |
| Total | 19726 |

All 680 DATA words are data emissions. The 24 BSS words are not
stored. The four copies of the 64-word __clz_tab table in TEXT
are classified as data, not instructions. There are 121 distinct
instruction opcodes and 193 encoded address categories under the
same classifier as v164 (239 candidates before filtering).
Separating absolute and relocated forms gives 214 categories.
These are encoding categories, not full semantic operand forms.
15 optimizer replacements are traced and checked.

All 4667 relocation records are associated with their actual
word classes: 4649 instruction relocations and 18 literal
relocations. The 3646 examined direct, locally relocated control
targets are within instruction-classified TEXT. 464 PUSHJ sites
are recorded, including four indexed calls. No low-opcode UUO or
700-series I/O instruction is observed in the classified bodies.

## Limits and remaining work

Instruction classification is emission provenance, not proof of
dynamic reachability or correctness of every executable path.
Computed/indexed calls, return targets, symbol-mediated transfers,
fallthrough and skip behaviour, and literal/address dependencies
need semantic review; the direct-target check is deliberately
limited to the enumerated opcode families and local RH18
relocations. Source-level strict-base assembly is an encoding
guard, not independent hardware execution. No new guest tests.
G4b2 must reconcile actual dependencies and address/operand
families; G4c must join exact object hashes to existing F/D/E
and runtime semantic evidence, testing genuinely uncovered cases.
G2 parent and G5-G7 remain open.

No implementation change, production installation or commit.
DAS size work deferred. source_complete=false, deployment_ready=false.

Replay:
  tools/audit-gcc-pdp6-runtime-words-v165.py
  --git-root HOME/git
  --prefix HOME/tmp/gcc-task-g3-darc-index-v163.cOw3KFE6/prefix-v163
  --build-work HOME/tmp/gcc-task-g4-runtime-v164.eYyFQiu5/rebuild-r2-v164
  --work NEW_DIRECTORY --output NEW_MANIFEST

Evidence: HOME/tmp/gcc-task-g4-words-v165.2ABwXIlh.
Manifest: PDP6-GCC-RUNTIME-WORDS-20261205-V165.json.
SHA256: 2afdab3f89ab984643d87d8cdf61fbf1433e548cabbe5170c72a893b44525074.
