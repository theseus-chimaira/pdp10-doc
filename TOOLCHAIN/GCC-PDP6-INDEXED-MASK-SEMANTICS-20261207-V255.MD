# PDP-6 GCC indexed mask semantics and original obligation ledger v255

Private compiler v252, retained V8 DAS, v254 static candidate coverage
unchanged. No production source change.

## Scope and proof

Close the bounded register-word semantics of 17 static indexed-mask
alternatives: codes 256, 257, 258, 259, 263, 264, 271, 277, 279,
283, 284, 289, 290, 297, 298, 304, 305 (all alt0).
Use the exact source MD pattern. Independent opcode/function table.
Let A be the preinstruction AC value and X the preinstruction index
register. For right-mask patterns E=(X+K) mod 2^18, with K=0 or
an I-class constant. For left-mask patterns the corresponding
quantity is E<<18, with a legal L-class constant K<<18 and
multiplication/shift by 2^18 modulo 2^36. Normalize actual RTL
expression trees using these identities, then compare the four
Boolean input combinations for each of the two halves (136 checks).
This establishes value equivalence for all 36-bit input words and
legal I/L constants; it is not merely a sampled word-value test.
Single instruction consumes the old index and old AC before the
destination update, including A=X. No memory operand; no scratch
registers or extra storage. Indexed immediate E is not dereferenced.

940 actual recognizer/strict-constraint/printer cases across base and
PDP6, 71 and 72 ABI, with independently derived machine words and no
relocations. Five register assignments include destination/index
identity and AC16 index, with sampled legal constants. All 65800
positive guest-result checks, 740 AAP/SIMH runs, of which 68 are
deliberate wrong-result controls. All other ACs, SP and fixture
memory checked. 68 valid and 176 invalid strict constraint controls
across the four profiles: AC0 index, mismatched tied input, invalid
I/L constant. An algebraic negative rejects changed AND to IOR.

## Exact obligation domain

The 283 historical obligations originate in the 283 nonempty,
non-split alternatives not naturally observed in the v233 source
ledger (382 total static alternatives). Carry changes 135/136
each introduced one additional alternative, yielding 285 current
paths in the same 283 obligation groups. Preserve original IDs
and map each to exact current definition/hash/alternative.
The separate 99 paths (94 historical naturally witnessed, four
zero-output, one split-only) are not silently included in this
denominator or newly declared semantically closed.

17 original groups / 17 current paths reviewed in this checkpoint.
266 original groups / 268 current paths remain open. Every reviewed
entry links current semantic and strict-constraint evidence by
hash. All 379 static candidate witnesses remain current. Five
ledger/proof negative controls: omitted group, duplicate group,
false closure, missing path and changed Boolean operation.
Consolidated audit twice byte-identical.

## Limits

This is bounded RTL register-word equivalence, not proof of all
compiler producers, all flags or interrupt/timing behavior.
Do not infer completion of memory/volatile, multiword, dynamic
or generic lowering obligations from these proofs. Timing for
reviewed paths remains open; 121 dynamic and 104 lowering roots
remain queued. The 2262 observed-form ledger remains unchanged.
No compiler or assembler repair, install or commit. Next review
the memory/both-destination Boolean patterns, including alias and
volatile read/write obligations.

Work: /home/theseus/tmp/gcc-semantic-v255.kPdrrdwP.
Manifest: PDP6-GCC-SEMANTIC-LEDGER-FINAL-20261207-V255.json.
SHA256: 2ad85175556310c4b7ecbc6d5dd2bf7044db6c799db5e31ac110cb0c4c9bf1f9.
Three tools and three reports registered.
source_complete=false, deployment_ready=false.
