# GCC PDP-6 scalar metadata and frame qualification (G5a3b2a, v176a)

## Predicate boundaries

No compiler implementation change. Use the actual v175a cc1,
breaking at rest_of_compilation after C types are initialized.
Build explicit MEM objects and declaration metadata via GCC
constructors. The initial preliminary probe at the earlier
speed-cost breakpoint failed because C types were not initialized;
the final probe constructs metadata at the later breakpoint.

240 distinct synthetic combinations: QI/HI/SI, direct symbol,
ordinary register, hard frame register, stack register, nested
MEM address, absent/char/short/int/pointer/field metadata,
scalar flag, alignment and known/unknown/nonzero offsets.
The base combinations and focused SI offset/alignment extensions
are deduplicated. Both architecture selections and both integer
ABIs, O0/O2/Os: 2880 probes across 12 profiles. Results agree
across profiles.

| Class | Shapes |
|---|---:|
| General and narrow-slot predicates accept | 8 |
| General predicate only | 113 |
| Both reject | 119 |

The narrow-slot predicate requires SI, general acceptance,
known zero-offset VAR_DECL of precision nine in this matrix.
Pointer declarations and nested MEM addresses reject; anonymous
unflagged narrow frame objects reject. None of the full-word
int or FIELD_DECL cases receives the destructive slot shortcut.
The tested declaration class is VAR_DECL; PARM_DECL/RESULT_DECL
are allowed by source but not separately probed here.
The general predicate accepts some field, full-word and
anonymous subword-aligned SI shapes. A positive synthetic
classifier result is not proof of legal RTL producer reachability
or physical word-promoted layout. In particular a hard register
number alone does not establish a frame object's provenance.

## Semantic execution

Eight fixtures, both architecture selections and integer ABIs,
O0/O2/Os: 96 exact independent DXR/map replays and 192 guest
results on AAP/SIMH. Seven existing fixtures cover pointer
insertion into outgoing slots, packed QI arrays, packed record
byte position, volatile indexed fields, cast promotion, stack
narrow arrays and relocated stack accesses. New fixture
gcc-pdp6-frame-slots-v176a.c checks 11 boundary values, eight
positions and four signed/unsigned native narrow types with
a volatile local pointer, separate scalar slot, record array,
noinline reader/writer and neighboring word guards.
Final RTL and actual assembly hashes retained.

Initial wider harness attempted two compile-only fixtures
without main and a standalone fixture needing stdio; these
failed to link. They are excluded from final v176a rather than
counted as semantic failure or success. All 96 final cells
executed; no initial partial matrix included. No new correctness
defect established by the completed final matrix.

Two retained metadata audit passes and two retained semantic
audit passes reproduce their original manifests byte-for-byte.
This is repeated evidence validation, not another full guest
execution matrix. Exact cc1, sources, tools, archive inputs
and retained metadata log identities bound.

## Remaining scope

G5a3b2a bounded classification and execution checkpoint complete.
General predicate/fallback closure still requires mapping the
broad-only cases to actual producer/consumer RTL provenance and
checking remaining store pricing. No blanket predicate narrowing
made on synthetic evidence. G2 parent and G5-G7 remain open.
No new compiler build, runtime rebuild, cross-CPU sweep,
measured speed/RAM change, production installation or commit.
DAS size deferred. source_complete=false, deployment_ready=false.

Replay tools:
  audit-gcc-pdp6-scalar-metadata-v176a.py
  test-gcc-pdp6-scalar-frame-v176a.py
Both accept --git-root, --prefix, --work, --output and --audit.
Candidate: HOME/tmp/gcc-task-g5-scalar-metadata-v175.FZ2Z5ozH/prefix-v175a.
Evidence: HOME/tmp/gcc-task-g5-frame-v176.Gl2gFElM.
Final manifest: PDP6-GCC-SCALAR-METADATA-FINAL-20261205-V176A.json.
SHA256: c0d2ce986e4959fde9478ec7f1711433d0bad0bc7a9fe51152ac444c7d4f285f.
