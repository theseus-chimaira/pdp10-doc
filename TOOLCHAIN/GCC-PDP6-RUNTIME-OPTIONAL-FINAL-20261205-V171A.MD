# GCC PDP-6 optional runtime semantics and bounded G4 closure (v171a)

## Remaining optional runtime exports

All 15 remaining member instances (15 distinct objects) have
execution evidence. The exact current archive provider is bound
for every tested export; actual caller symbol relocations are
required. Complete fixed-base DXR headers, images, load bitmaps
and symbol maps independently reconstructed.

| Test family | Linked configurations |
|---|---:|
| Heap arena allocator | 12 |
| Floor, finite pow and errno | 12 |
| Stdio v1 integer and variadic formatting | 12 |
| Stdio v2 integer and variadic formatting | 12 |
| Stdio v3 integer and variadic formatting | 12 |
| Stdio v3 floating formatting | 12 |
| Stdio v2 explicit callback | 12 |
| Stdio v3 explicit callback | 12 |
| DAIMOS console adapter with mock service | 6 |
| Total | 102 |

All 204 guest executions pass on AAP and SIMH PDP-6.
Base/PDP-6 architecture selection and native71/raw72 ABI,
O0/O2/Os callers. Native console adapter is native71 only.
The heap fixture checks reuse, coalescing, calloc zeroing and
size overflow, realloc preservation and failure. Math fixture
checks finite floor/pow, independently computed fractional
witnesses, errno preservation and domain/range failures.
The existing v1/v2 integer fixture is also applied to v3,
with its deliberate unsupported-float check changed to the
supported v3 result. V3 float oracle adds exact formatting
witnesses and large precision/count boundaries.

New callback fixture checks output bytes, context pointer,
nine-bit character, null callback and error propagation for
both v2/v3 and both ABIs. The actual native console adapter
runs with a C mock dsys_writechar that records stdout descriptor,
characters, successful returns and partial-output failures.
No monitor implementation is substituted into the shipped
archive. The genuine DAIMOS syscall.s veneer is separately
linked, without relaxation, with base/PDP-6 native71 clients;
independent full DXR/map replay and WRITECHAR instruction words
062001000000 / 263740000000 checked. Both links without the
veneer reject. This is link-only, not booted syscall execution.
Prior G3 UUO qualification remains complementary.

Initial v171 caller compilation incorrectly carried KCC's
include path from the previous ctype test into GCC variadic
tests. The final v171a uses the GCC header domain and existing
test support headers. Initial genuine-veneer oracle had a
misplaced index bit in its expected literal; corrected to the
independent opcode/index expression. Neither initial failure
established a production defect. No implementation changes.
Two audit-only passes reproduce each final report byte-for-byte.

## Final G4 reconciliation

All 20 archive hashes, 263 member instances and 150 unique
object byte identities reconciled against the v164 build,
v165 instruction, v166 dependency and v167-v171a semantic
evidence. Every exported name has a disposition.

| Category | Member instances | Distinct objects |
|---|---:|---:|
| Guest evidence | 235 | 136 |
| Static validation or explicit exclusion | 28 | 14 |
| Total | 263 | 150 |

The bounded execution evidence comprises 566 exact linked
configurations and 1132 guest runs (v167 190/380, v168 112/224,
v169 88/176, v170a 74/148, v171a 102/204).
Independent concurrent v169 repeat evidence overlaps the
same contracts and is not added to these totals. The separate
two genuine console links and two negative controls are not
guest runs. Two final source-bound reconciliation ledgers
are byte-identical; this does not repeat the guest matrices.

G4 closed within bounded compiler-facing scope. Every member
has a build input, instruction/data classification, relocation
and extraction mapping, and semantic evidence or explicit
structural/excluded disposition. Unsupported extended address
tables, dummy divider and hosted initialization scope unchanged.
No full numerical enumeration, dynamic path or timing proof;
console monitor service execution still requires booted DAIMOS.
G2 parent coverage and G5-G7 remain open. Next G5 semantic
operand and pricing reconciliation, including general scalar
MEM/standalone stores, alias/interference, pair operands,
special timing formulas and exceptional RTL.
DAS size deferred. No production installation or commit.
source_complete=false, deployment_ready=false.

Replay tools:
  test-gcc-pdp6-runtime-optional-v171a.py
  test-gcc-pdp6-runtime-console-link-v171a.py
Both accept --git-root, --prefix, --work, --output and --audit.
Final audit:
  audit-gcc-pdp6-runtime-final-v171a.py
  --git-root HOME/git
  --prefix HOME/tmp/gcc-task-g3-darc-index-v163.cOw3KFE6/prefix-v163
  --output NEW_MANIFEST

Evidence: HOME/tmp/gcc-task-g4-optional-v171.aEGLRAAl.
Manifests: PDP6-GCC-RUNTIME-OPTIONAL-20261205-V171A.json,
PDP6-GCC-RUNTIME-CONSOLE-LINK-20261205-V171A.json,
PDP6-GCC-RUNTIME-FINAL-20261205-V171A.json.
Final SHA256: b34aa99ca3dee98402e5f076322649f555b735e1b9784869b6bb4d128ed93bcd.
