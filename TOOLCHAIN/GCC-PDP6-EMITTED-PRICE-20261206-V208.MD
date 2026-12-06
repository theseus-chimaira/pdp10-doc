# PDP-6 GCC emitted instruction and price join (v208)

## Scope

Evidence-only checkpoint on the unchanged v205a compiler.
Use exact source/tool/archive bindings from v207. No new compiler,
assembler, linker, ABI or runtime change.

## Encoded form inventory

The v165 private DAS provenance instrumentation is regenerated
byte-identically from the unchanged assembler source. Strict
base encoding of all 667 distinct assembly/object pairs (plus
two startup objects) reproduces the qualified object bytes.
Deduplication requires both assembly and object identity.
All 924 natural configurations (844 main, 64 supplementary
SCmode, 16 large RH18) independently replay their archive
selection, relocation, complete DXR bytes and symbol map.
The v165 instruction/noncode partitions of all 263 shipped
runtime members are checked against the unchanged archives.

The joined inventory contains 849637 linked instruction-word
instances, including 837085 compiler instruction-word instances,
and 19021 instruction-word instances in the shipped archives.
These are static image instances, not executed instruction counts.
There are 113 linked numeric opcodes, 121 in runtime members,
140 in their union, including terminal HALT. Strict encoding
and explicit instruction provenance avoid treating literals,
inline data and padding as executable instructions.

Normalize opcode, AC, I, X, immediate/encoded EA residency,
obvious AC alias and relocation presence. A contextual control
target/count is not necessarily a fetched operand. The 2149
normalized forms join the existing 14 direct timing manifests
as follows:

| Disposition | Forms |
| --- | ---: |
| Fixed isolated direct sample class | 440 |
| Direct AC alias, isolated model validated below | 45 |
| Context-dependent instruction family | 886 |
| Context-dependent effective address | 745 |
| Unlinked archive relocation context | 32 |
| Terminal HALT (no following IT0) | 1 |

Every nonterminal opcode has basic timing evidence. Fixed-class
membership is not an exact arbitrary-operand or complete batch
price. Context classes do not automatically mean that the GCC
cost hook returns unknown or that their instructions are missing;
they identify the additional information needed for a justified
price. No extrapolation from opcode averages to isolated prices.
No context-other classification or unsampled opcode occurred.

## Direct alias timing

The actual 45 direct fast-AC aliases use 13 opcodes. The new
test-aap-price-word-alias-v208.c reuses the independent result
and IT0 probe and tests those opcodes with every AC number
(0..15), 78 patterns including carry boundaries, both signs and
asymmetric halves. The existing independent word timing model
predicts all 16224 isolated intervals exactly; next PC and
destination values also pass. No formula or compiler change.
The reproducible audit rejects a missing sample, a duplicate
sample and a one-tick corruption. This closes the tested direct
alias class, not arbitrary indexed/indirect aliasing.

## Independent integration change

The DAIMOS Makefile changed during this audit: EDCORE line-editor
dependencies and a DSH image-size guard were added. Reversing
only the exact reviewed additions recovers the previous source
hash. All four actual Makefile/driver libgcc selections match
the retained archive identities. No userland Makefile edit was
made by this task; no complete DSH/EDCORE boot qualification.

## Evidence and boundary

Compiler: HOME/tmp/gcc-packed-sc-v205.BqNSuPN2/prefix-v205a.
Work: HOME/tmp/gcc-emitted-price-v208.Vr39smhr.
Manifest: pdp10-testkit/manifests/PDP6-GCC-EMITTED-PRICE-FINAL-20261206-V208.json.
SHA256: 7447dfc1b89e611e490649fb3d8236f2bc102e62782aa38b3d5262d36667eba0.
The detailed 47.6 MB JSON ledger is retained as a deterministic
gzip manifest (both compressed and uncompressed hashes bound);
the alias TSV and report are separate ordinary manifests.

924 natural configurations and 1848 prior guest results,
1536 transaction intervals and 24 prior synthetic configurations
remain bound. No redundant full guest sweep. The 1663 remaining
contextual forms require bounded formula/policy joining, not
1663 missing instructions. The current packed-access corpus
does not exhaust the historical 220 eligible numeric opcodes:
native floating arithmetic in particular still needs source-
bound reconciliation with the current compiler. G2/G5 finite
coverage consolidation and G6/G7 remain open.
No physical timing, RAM/speed improvement, installation or commit.
source_complete=false, deployment_ready=false.
