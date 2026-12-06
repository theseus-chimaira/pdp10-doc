# GCC PDP-6 G3b2a: DAS operand fields and data directives (v145b)

## Implementation

Replace the permissive instruction AC/device reader with the existing
optimizer's bounded octal scanner, generalized to an explicit field
limit. The complete token must be consumed. AC and index fields are
octal 0..17; I/O device codes are octal 0..774 in increments of four.
An arbitrarily long index cannot wrap into a valid field. Preserve
ordinary modular 18-bit effective address arithmetic.

Literal EA parsing now consumes and encodes a valid index suffix,
preserves indirection (including intervening whitespace), and rejects
arbitrary trailing text. DOBJ literal relocation remains a local RH18
relocation with a zero Y placeholder; direct DXR relocation is unchanged.
No literal-plus-offset expression syntax is added.

POINT splits only top-level commas, so an address may contain a
nested instruction literal. The legacy POINT-as-EA spelling validates
all pointer fields before taking its I/X/Y fields; outer indirection
is preserved. POINT retains the raw six-bit S encoding domain and
position -1..35, not a claim that every raw pointer is usable.

BYTE accepts nested parenthesized absolute widths in 1..36 and
requires a value after each width. Empty and trailing fields are
errors. Preserve the existing comma/whitespace field separators and
deliberate low-bit masking of values. Both phases use the same
width-prefix and field-boundary parsers.

## Qualification

Independent bitfield and packing oracles check the actual object words
and explicit relocation entries, not only agreement with v144.

| Matrix | Words per assembler |
| --- | ---: |
| AC/index/indirect combinations | 512 |
| All device codes and I/O functions | 1024 |
| Literal AC/index/indirect combinations, deduplicated literal | 513 |
| POINT raw size/position combinations | 2368 |
| BYTE all widths | 78 |
| Total | 4495 |

The 512 literal instruction occurrences have 512 checked RH18
relocations. The old assembler discards 480 nonzero index fields.
All five candidate matrices pass. Six additional positive encoding
controls pass, including nested POINT and BYTE and outer indirection.
All 145 candidate malformed-source mode controls reject; v144
incorrectly accepted 115 (23 distinct source forms across five
modes). Five modes are DOBJ, folded DOBJ, direct DXR, folded DXR,
and folded pipe DXR.

Both AAP and SIMH execute the indexed and indirect literal fixture:
20 repaired comparisons per model; 10 expected old wrong results
per model across five modes. A second fixture reads the opcode from
a nested instruction literal through POINT: five additional repaired
comparisons per model, with the old assembler rejecting all five
assembly modes. Total: 30 guest runs, 50 correct candidate result
comparisons, 20 reproduced old mismatches. I/O checks are encoding
only; no device execution is implied. The first test attempt used
an incorrect expected top nine bits of a zero-extended octal literal;
the accepted oracle corrects this, not the assembler.

Replayed G3b1: 457 spellings, 8226 unrestricted comparisons,
2742 strict checks per version, 342 focused mode controls and
520 old strict acceptances rejected. G3a: 230 candidate guest
comparisons pass again. All existing fast/full DAS, optimizer,
DOBJ/DARC/DLINK integration, layout and phase transport suites pass.
72 actual GCC -c objects retain the v144 hashes and all 20 archives
retain the v142d hashes. The 47 remaining opt_* function bodies are
unchanged; the former opt_octal_ac is generalized and shared with
the encoder. The exact changed source regions are reconciled and
two independent rebase/object replays are byte-identical. Inventory
and ownership audits pass (811 scripts, 665 special suites).

## Resident storage

The initial v145a shared BYTE field helper grew native DAS1 by 76
words. v145b moves the delimiter check into the existing prefix
parser, preserving the grammar without that helper.

| Image | v144 | v145a | v145b | BSS | v145b process |
| --- | ---: | ---: | ---: | ---: | ---: |
| DAS | 378 | 378 | 378 | 0 | 1402 |
| DAS1 | 14856 | 14932 | 14893 | 835 | 16752 |
| DAS2 | 13383 | 13385 | 13346 | 637 | 15007 |

All candidate native DXR formats validate. v145b reduces both phase
images relative to v145a (39 words each). Compared with v144, DAS1
grows 37 words and DAS2 shrinks 37. These phases do not necessarily
reside simultaneously: the combined image size is unchanged, but
the maximum steady-state process grows 37 words. DAS1 still exceeds
the 16384-word gate, now by 368 words; the existing strict phase
image ceilings also remain unmet. No size gate is relaxed and no
native guest execution or cycle measurements are asserted.

## Remaining G3b2 work

G3b2a is complete within the field/directive scope. G3b2b must fix
confirmed mnemonic recognition and alias/literal resolution defects:
MOV1E, MOVEI1, CONO0 and JRSTF0 silently resolve to real opcodes
because mnemonic key functions discard nonletters. A mutable symbol
named JEN can replace the fixed-AC mnemonic inside [JEN 0123],
causing incorrect literal canonicalization. Preserve valid JCRY0/1
and the legitimate aliases while enforcing exact mnemonic identity.
Review phase-1 and phase-2 membership separately; account for native
image costs. G3c relocation/link review and G4-G7 remain open.

Evidence: HOME/tmp/gcc-task-g3-operands-v145.6tGYkYl1.
Manifests in pdp10-testkit/manifests:
PDP6-GCC-DAS-OPERAND-REPLAY-20261205-V145B.json
PDP6-GCC-DAS-OPERAND-REBASE-20261205-V145B.json
PDP6-GCC-DAS-BASE-ENCODING-REPLAY-20261205-V145B.json
PDP6-GCC-DAS-OPTIMIZER-REPLAY-20261205-V145B.json

DAS source SHA256:
41cf7f6b7997be5e85dc488b23837c7326a66b347bbf7aad6de281ee5ab50278
DAS SHA256:
c8b7a4ae1e8c60fe0ebda7baf15b5ff92cfb39ab45d301a4ea2047b3986a2bed
DAS2 SHA256:
ac787270d14b20176b9877894c4f9939ffe65457ea1cf2163c96b0eb6988625d
Rebase SHA256:
f851d68e46ddcb62d9ac5f88657551802ca288b4b25756e1991a12bbf582a074

No production installation, commit, DAIMOS implementation change
or physical hardware qualification.
source_complete=false, deployment_ready=false.
