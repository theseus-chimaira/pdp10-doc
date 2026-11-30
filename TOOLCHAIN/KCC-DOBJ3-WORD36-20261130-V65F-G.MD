# Full-word relocation, v65f/v65g (2026-11-30)

DAIMOS dff27f86, DAS d7e24b5, testkit 18df5feb/e94bb5ae.

## Object contract

DOBJ3 has a distinct sixbit magic and retains the DOBJ1 five-word
header, symbol records, and three-word relocation triples. Types 1-4
retain their original meanings. Kind 7 (WORD36) replaces the entire
destination word with anchor plus addend modulo 2^36. Kinds 5 and 6
remain reserved here; DOBJ2 has its own global-address contract.

The first relocation word identifies the stored location section,
kind, target section and site offset. Reserved bits must be zero.
The second word has zero LH; for target ABS, its RH is a one-based
symbol index; for TEXT/DATA/BSS it is an exact section anchor offset,
including section end. The third word is the untruncated modular
addend. DOBJ3 sites are sorted by section and offset; WORD36 occupies
both halves and cannot overlap another relocation. Readers reject
invalid kinds, anchors, sites, indices, overlap and reserved bits.

Host/native DLINK resolve at nonzero fixed base. A genuinely absolute
symbol can be resolved at zero base. Relative WORD36 at zero base
fails closed, because DXR1/2 RH-only maps cannot propagate carries.
MRES1 is also not a full-word carry map. Host folding/superoptimization
and DLINK fold plans reject DOBJ3 until relocation-aware support exists.
DARC preserves DOBJ3 member magic and full records. Native object
validation streams records without a new persistent relocation array.
Native linker uses three extra stack words for full-word veneer use
tracking, so a symbolic address cannot be mistaken for a relaxable call.

## DAS emission

Explicit syntax:

    .word %WORD36(anchor,addend)

An absolute addend is evaluated separately from the anchor. A local
anchor retains section identity and offset; an external anchor retains
the symbol index. Absolute expressions need no relocation. Legacy
RH18/LH18 emission is unchanged. DOBJ3 is selected only when a WORD36
relocation is emitted, and mixing with DOBJ2 is rejected. .long and
literal pool forms use the same encoder. Host sorts records in place;
native scans the existing disk scratch twice, once per stored section.
No extra native relocation array is allocated. Native phase 1
recognizes parenthesized literal pseudo-operators; phase 2 uses one
extra resident format-selection word.

## Verification and size

v65f: 58 host checks, eight native linker configurations on PDP-6,
KA10, KI10, KS10 with and without optimization, 53 host and eight
native DOBJ1 regression configurations PASS. Native linker executes
against controlled word-file I/O, not a full DAIMOS guest session.

v65g: exact assembled records, six fixed-base linked images, eight
negative cases, legacy fast suite, native writer host-mock test and
legacy DOBJ/DARC/DLINK integration PASS. 22 KCC console regression
cells with the combined staged toolchain PASS. Native assembler
phase images built; native DAS guest execution is not yet verified.

Native image/BSS word counts:

| Tool | Baseline code/BSS | Candidate code/BSS |
| --- | --- | --- |
| DLINK | 5071/8483 | 5418/8483 |
| DARC | 2798/541 | 3014/541 |
| OBJDUMP | 3201/45 | 3449/45 |
| DAS1 | 14634/787 | 14656/787 |
| DAS2 | 12982/588 | 13327/589 |

DAS1 plus 1024-word stack totals 16467 words, already above the
historical 16K process target before this change (16445 baseline).
DAS2 plus stack totals 14940 words. These are static/stack-reservation
figures, not measured peak runtime memory. Native KCC phase code and
images are unchanged.

## Installation

The verified host DAS, DAS2, DLINK, DARC, OBJDUMP, P10FOLD and P10SUPER
were installed together from the combined versioned local.tar.gz.
The prior binaries are retained individually in install-v65g/previous.
Archive SHA256:
c8174caba3b50e4d69ec5d0bf4b0f5ea3dbeaaac60ec9e3c31b7fc51e32fcab2.
Native images were not installed.

Evidence:
- $TMPDIR/dobj3-v65f.uHjjSO82/
- $TMPDIR/das-word36-v65g.pbk9gu1V/

## Remaining boundary

KCC does not yet emit WORD36. The 44 historical symbolic initializer
cells remain unresolved; the historical KCC residual remains 484.
No unsupported cell changed. Rebase/load-map, MRES, and folding
support are still open. No original runtime-failure cohort replayed.
