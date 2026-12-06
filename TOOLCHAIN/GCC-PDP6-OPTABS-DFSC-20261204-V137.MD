# GCC PDP-6 generic dispatch inventory and DFSC rejection (G2.3, v137)

2026-12-04. Private compiler candidate. The unfinished v136 probe
passed its live-table comparisons but stopped at the incorrectly
named sign_expand_binop source extractor. The v137 inventory replaces
that unaccepted attempt and adds the separate implicit-libfunc table.

## DFSC builtin failure and repair

The pre-KI10 DFSC constructor deliberately FAILs. The only caller of
that constructor is expand_builtin_fsc for the explicit machine-
specific __builtin_dfsc, not a generic optab. Unlike a generic
constructor failure, null RTL returned from this builtin cannot fall
back to a generic operation. A parsed call crashes v135.

Reject the unsupported pre-KI10 builtin in expand_builtin_fsc before
expanding its arguments. The ordinary compiler diagnostic is
"__builtin_dfsc requires KI10 or later"; return a mode-typed zero
only for compiler error recovery. Do not invent a software DFSC
implementation or emit a later-CPU instruction. Leave the existing
KI10 and XKL2 lowering unchanged. Ordinary C floating arithmetic is
unaffected. 12/12 old crashes reproduced; 12/12 clean diagnostic
rejections, no assembly output, base/native166, both ABIs, O0/O2/Os.
KI10 and XKL2 compile-only positive controls preserve assembly bytes;
no later-CPU execution qualification claimed.

## Generated registration and actual dispatch

Regenerate insn-opinit.c with genopinit and require byte equality.
Map 109 generated registrations (118 assignment destinations) to
stable MD definitions and their profile predicates. Read actual
initialized optab, conversion, block, setcc and branch tables using
GDB on all 64 configured profiles; check the actual profile globals
as well. The complete direct slot domain inspected is 25,481 slots
per profile, including empty entries. Exactly two ABI-specific
configurations remain, unchanged from the v136 direct-table probe.

| Populated entries | Native71 | Raw72 |
| --- | ---: | ---: |
| Operation handlers | 56 | 54 |
| Extension | 7 | 5 |
| Float conversion | 9 | 9 |
| Truncating fix conversion | 2 | 2 |
| Block move and clear | 2 | 2 |
| Setcc | 10 | 10 |
| Branch constructors | 10 | 10 |
| Total direct | 96 | 92 |

Both configurations have 143 optab library slots (127 distinct
names) and 96 populated implicit-libfunc slots out of 97. Union:
223 distinct potential library names. Initialization is not proof
of C-level reachability or export from a particular archive.
There is no combined conditional branch optab registered despite
existence of cbranchsi in the MD. Reject negative controls for an
omitted entry, an injected direct cbranch entry, and the wrong ABI.

## Generic source and replay

Pin 34 generic function bodies, with 859 lexical call occurrences.
Distinguish direct constructor, predicate coercion, failed sequence
rollback, widening, word/complex decomposition, library fallback,
comparison and flag synthesis, mode conversion, reload and final
recognition. The PDP-10 post-reload ZERO_EXTRACT subreg repair
invalidates old recognition; the local SP address fix creates
explicit MOVEI effective-address RTL and removes stale equality
notes. Generic dispatch source mapping is bounded, not an exhaustive
call graph or semantic proof.

New host-generated DF comparison oracle uses eight exactly
representable finite dyadic values including zero and a pair with
significant low-word difference. All 64 ordered pairs, six relations,
value and branch forms, plus eight comparisons against zero.
Reuse wide arithmetic, DF register-pair reload, addressed stack
parameters, nested calls under reload pressure and packed pointer
movement oracles. 72 compiler cells, base/native166, both ABIs,
O0/O2/Os, 144/144 AAP/SIMH guest checks PASS. Every before/after
assembly is byte-identical; all 20 runtime archives byte-identical.
The private native71 runner retains the earlier isolated libc alias.

Final RTL observations: 15,756 named occurrences in 66 patterns,
all mapped to candidate generated codes. 940 cbranchsi occurrences
use only EQ/NE/LT/LE/GT/GE. Emitted library call sites: 216 __cmpdf2,
24 __adddf3, 12 __divdi3 and 72 __main. These are compiled occurrences,
not execution counts. Unnamed/unrecognized dump nodes are not a
new instruction inventory or proof of exhaustive recognition.

The only backend source delta is the builtin diagnostic and error
recovery. All historical non-MD writer call sequences unchanged.
570 MD definitions, 565 generated rows, 580 mapped output paths,
103 mapped lowering roots, all 64 profiles and generated
emit/output/code tables unchanged. Prior runtime evidence remains
historical where not replayed. Ownership audit: 790 scripts,
zero issues.

Tools in pdp10-testkit/tools: inventory-gcc-pdp6-optabs-v137.py and
test-gcc-pdp6-generic-v137.py. Manifests in pdp10-testkit/manifests:

* PDP6-GCC-MD-INVENTORY-20261204-V137.json
* PDP6-GCC-OPTABS-20261204-V137.json
* PDP6-GCC-GENERIC-REPLAY-20261204-V137.json

MD SHA256: 243108c18c38e844658a8a31bb043f256df29047658d5ad20de0310ec4590083.
Optab SHA256: 1bed2cb4588773dff6ac4bd0e21998539b8bf9ebab9b8ea5aa49bfa422580329.
Replay SHA256: 21d65a971a314654a2be3e8074a02bd5c952e150ca28998a1e8b6dccf5a599ed.
cc1 SHA256: f11fc6545d86efc3f11b63f6810c1162e97e2e79e797347db02932619df71ab9.
Evidence: HOME/tmp/gcc-task-dfsc-v137.pi5Kk1lG.

G2.3 remains open for prior scalar store, combined assignment/alias,
pair metadata, pointer wrap and constant ADJBP count-narrowing
obligations, and any remaining generic transitive coverage. G3-G7
remain open. source_complete=false, deployment_ready=false.
No production installation, commit or DAIMOS source modification.
