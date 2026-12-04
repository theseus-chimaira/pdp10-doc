# PDP-6 GCC integer ABI object metadata v40

GCC 84309265; DAS 13e6895 (manual daa7412); daimos-tools b1de822;
DAIMOS host tools 43d5d54e; testkit 36547b59. Continues v39.

## Wire contract

The existing five-word DOBJ header is retained. An A suffix in the
SIXBIT magic distinguishes tagged DOBJ1A, DOBJ2A and DOBJ3A from
legacy DOBJ1/2/3 (trailing space). Header word 3, zero-based, retains
the relocation count in LH18 and carries integer ABI in RH18:
71 or 72, decimal. Legacy objects must have zero in that field.
Other combinations are invalid. No sections, relocations, symbols,
archive index offsets or loaded image words are added. DARC1 member
serialization preserves the tag. DXR and P10X1 are unchanged.
The changed magic makes older readers reject tagged input instead of
silently dropping the metadata.

Host DAS accepts .abi native71 and .abi raw72. Repeated matching
annotations are legal; contradictory or invalid annotations fail.
Untagged source retains the existing format. The directive is host-only;
no resident native assembler state or code is added. Direct DXR assembly
validates the directive but the executable itself has no ABI tag.
GCC bare-target C assembly, including -S, emits a tag. libgcc1.s also
annotates preprocessed assembly members. The only untagged libgcc member
in each archive is the ABI-independent abort assembly member. GCC uses
its existing sticky explicit raw option contract when both flags occur.

## Link contract and scope

Both host DLINK implementations check tags of explicit roots and
actually extracted archive members before relocation. A link's ABI
is fixed by the first tagged object or by --integer-abi=71/72.
Contradictory options or tagged objects fail. Unused incompatible
archive members are not errors. MRES object packaging preserves the
selected ABI. The GCC driver and p10run pass the expected ABI explicitly,
including when no compiler helper is extracted. Objdump displays the tag;
DARC and the host folding and superoptimization readers preserve or
recognize the metadata. The testkit's independent DOBJ/DARC replay and
optimization size audit accept tagged objects without adding target words.

This is enforcement for tagged inputs, not a proof of arbitrary legacy
object compatibility. Handwritten and older GCC/KCC objects may be
untagged, including the shared native libc conversion member. They are
accepted as unspecified; callers must ensure compatibility. The default
native and raw core libc selection rules from v39 remain unchanged.
There is no general metadata support in the guest/native assembler,
archiver or linker, which must not be used with tagged objects. Existing
native KCC self-host work and untagged object formats are unaffected by
the host-only changes. Coordinated host toolchain upgrades are required.
No automatic adapter, runtime dispatcher or target RAM is introduced.

## Acceptance

Clean private build.sh --no-regen installation with rebuilt host DAS,
DARC, DLINK, p10run and both host object reader implementations. The
private compiler includes the unchanged pending native arithmetic diff
(SHA256 be3d377415d22a7ee5152da44bd9410cf80d67a0f5fcec54efad29ec260653d7).
The assembler was built from a clean isolated HEAD with the v40 patch;
the exact patch was integrated into the original dirty checkout without
committing its pending scratch-path changes. Combined checkout assembly
of the tagged probe matches the isolated build.

The 103 command checks in tools/test-gcc-object-abi-v40.py cover both
host linkers, malformed tags, direct and extracted incompatible objects,
unused archives, compatible image identity, MRES, objdump, folding tools,
DOBJ2A and DOBJ3A relocation and archive preservation, rejection by old
host readers, real GCC -c/-S, conflicting compiler option orders, direct
GCC links and p10run precompiled assembly mismatch rejection.

| Regression suite | Passed |
| --- | ---: |
| Raw shift/rotate | 20/20 |
| Raw arithmetic | 20/20 |
| Raw division | 36/36 |
| Raw floating conversion | 292/292 |
| Raw generic and direct checked overflow | 104/104 |
| Raw compiled checked arithmetic | 960/960 |
| Native direct runtime AAP/SIMH | 56/56 |
| Native/raw libc | 42/42 |
| ABI selection probes | 5/5 |
| Total | 1535/1535 |

Every one of the 1535 corresponding v39/v40 DXR images compares
byte-for-byte identical. The initial concurrent native libc run had a
wall timeout in kcc-libc-memcmp-words-v2-71-O0; its image matched v39
(SHA256 2b64d11e528d0b03e306d426f6844b48af8d8b2d5aaa61560961b25725bc9ac5).
Both complete libc suites passed in the lower-concurrency retry with
unchanged step limits. The v39 libgcc member content is identical after
removing the ABI metadata from v40. 55/56 native members tagged 71,
53/54 raw members tagged 72; abort remains unspecified. Both core libc
archives are byte-identical to v39. Testkit script ownership: 716, zero
issues. The new suite remains manual until production installation.

## Evidence and gate

HOME/tmp/gcc-pdp6-object-abi-v40.ME4A7CtM contains the private build,
installation, host tools and regression logs. Final metadata checks:
HOME/tmp/gcc-object-abi-v40.qy0q78oc. Native/raw libc retry:
HOME/tmp/gcc-multilib-v39.a5wopkz0. Other evidence paths are in the logs.

Native libgcc SHA256:
19530da99b094812ae06e192b66f52219eecbc296b9055a11e8795e2cc754e3b
Raw libgcc SHA256:
22c483271e67d64a05227412088595fb11981dc31f93c01df06a3f89e5e8409d
Native libc SHA256:
c45afd2b2d1c14a4d1dc16089a777a8ff79c08c72e11d727277421d4fe2ebfef
Raw libc SHA256:
db07049c2a5e561bacb4148cfa2dfbedc5c6b9deb9549faee721f08f86359b3a

Next: remaining Type 166 cost consumers and exceptional/runtime prices;
commit pending native arithmetic corrections, complete instruction and
runtime reachability audits and run the comprehensive regression gate.
Guest support for the tagged formats and explicit ABI declarations for
legacy inputs are outside this bounded host milestone. Optional raw
formatter/math/heap qualification, full 928-cell native timing matrix
and comprehensive compiler matrix remain open. No production install
or push. Deployment NOT READY.
