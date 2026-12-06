# GCC PDP-6 G3c2b: DOBJ addends and assignment identity (v151)

Both host and native DOBJ writers now accept only exact halfword
relocation addends in the inclusive octal range -0400000..0777777.
Local section bases are removed before validation. Explicit effective
addresses, POINT addresses, and explicit LH/RH fields no longer pass
through the legacy masking function. Full data-word expressions retain
the historical packed-LH-metadata/RH-relocation convention; this is
not general full-word arithmetic. Explicit WORD36 remains separate.
Empty explicit halves clear expression relocation state: previously
a missing RH could inherit the LH relocation and emit two records.

EQU and SET aliases of imported symbols retain an explicit external
identity, a full 36-bit addend, and a one-based object symbol ID.
A private hash domain in the existing spill-backed symbol store
retains the independent ID; SET snapshots use the same path.
Native phase export/import carries these symbol records without a
resident proportional array. The host-only SET relocation array is
removed, and section-relative local snapshots are evaluated against
the final section bases. Invalid local section identities are rejected
rather than inferred from the displaced value. Unresolved imported
aliases remain non-exportable as DOBJ definitions.

## Qualification

- 348 exact halfword/packed/empty-field object cells, 26 assignment
  and linked-image cells, 116 reproduced old failures. All candidate
  cells pass. Boundary addends, TEXT/DATA/BSS/imports, indexed EA,
  POINT, literals, packed words, alias chains and SET source-order
  snapshots are included.
- 242 prior dot objects, 1186 independently reconstructed images,
  60 candidate guest result comparisons, six negative and 15 direct
  controls pass.
- G3a optimizer, operand, mnemonic, quoted and mixed-literal replays
  pass. The standalone v144 inventory test expects the old fixed-AC
  alias-table syntax and fails on the later v146 representation.
  The v150a/v151 v144 collector outputs are identical (425 rows);
  the v146 exact 457-spelling matrix passes.
- Existing DAS fast/full, DOBJ/DARC/DLINK integration and WORD36
  emission suites pass. All 201 prior link fixtures and 72 actual
  GCC -c objects are byte-identical; all 20 archive hashes match.
  Current GCC driver selects the private candidate DAS.
- Two final rebase ledgers identical. Inventory audit: 677 special
  entries, no duplicate IDs, no unowned test sources, zero errors.

## Native images (RAM optimization deferred by project owner)

Native DAS, DAS1 and DAS2 build and pass DXR validation. These are
image/build checks, not native guest execution.

| Image | Image words | BSS | Process with 1024-word stack |
| --- | ---: | ---: | ---: |
| DAS | 378 | 0 | 1402 |
| DAS1 | 15849 | 837 | 17710 |
| DAS2 | 13888 | 639 | 15551 |

DAS1 is 1326 words over 16K. No size optimization or gate relaxation
in this step; size work is deferred explicitly. Native guest acceptance
is still outstanding.

## Remaining G3c

G3c2b is closed for the tested DOBJ halfword and imported-alias domain.
Direct DXR still accepts MOVE 1,start+01000000 and wraps the address:
separate representability review next (G3c2c). Forward EQU of a
later local label (X,later+1) is rejected by both v150a and v151;
classify/repair the supported forward-assignment domain without
mistaking a forward local for an import. Remaining relocation/link
review and G4-G7 stay open. No production installation or commit.
No physical hardware qualification.

Evidence: HOME/tmp/gcc-task-g3-addend-v151.g2qrlBKX.
PDP6-GCC-DAS-RELOC-REPLAY-20261205-V151.json and
PDP6-GCC-DAS-RELOC-REBASE-20261205-V151.json.
Rebase SHA256: 39b198a68f777621d0f3e230f6f3bcc941363fc1d1501a8a2600de3e69847617.
source_complete=false, deployment_ready=false.
