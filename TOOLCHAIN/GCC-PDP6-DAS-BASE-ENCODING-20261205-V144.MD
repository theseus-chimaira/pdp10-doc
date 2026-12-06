# GCC PDP-6 G3b1: DAS base-profile encoding (v144)

## Scope and implementation

The historical DAS strict DAIMOS integer profile (-B/-K) is not an
exact Type 166 ISA description. It intentionally excludes floating
point, even instructions implemented by the 166; it admits the KA10
JFFO spelling. GCC's architecture selection remains separate.

The v143 encoder checked strictness only for standalone ordinary
mnemonics. Fixed-AC aliases bypassed the check, as did instructions
in word expressions and literals. ADJSP and ADJBP also lacked the
nonbase table bit. The v144 repair centralizes the check in
parse_instruction_word, eliminates redundant lookup in pass2_stmt,
and corrects the two table flags.

AAP apr.c and SIMH kx10_cpu.c establish early JRST control-bit
semantics. The early AC field is a bit mask; the later extended
subfunction names do not describe the same operations. Preserve
explicit JRST with any four-bit AC mask, JRSTF/JEN and JFCL aliases.
Reject PORTAL, extended JRST and later paging aliases in strict
mode. Require canonical zero-AC IBP and XCT: later machines give
nonzero fields different semantics. These are strict-profile policy
restrictions, not claims that early hardware traps on those fields.
ADJSP and ADJBP named instructions are outside the base profile.
-K admits standard I/O mnemonics; -B does not. Named instruction
expressions obey the same checks as standalone mnemonics. Raw
numeric data words are intentionally not interpreted as instructions.

No change to the unrestricted opcode values or the 48 G3a
optimizer helper bodies. GCC v142d and its 20 archives are unchanged.

## Qualification

The original v143 encoding tables provide the frozen encoding
oracle, not an independent hardware legality proof. Actual old/new
DOBJ words are checked for direct, indexed, and indexed-indirect
operands, in standalone, WORD and literal contexts.

- 457 spellings: 390 main-table, 24 additional, 35 fixed-AC aliases,
  eight standard I/O mnemonics.
- 8,226 unrestricted word comparisons, all pass.
- 2,742 strict -B/-K checks per assembler version. 520 previous
  acceptances rejected by v144; no old rejection becomes acceptance.
- 342 focused old/new mode controls (DOBJ, direct file and pipe,
  optimized); 27 candidate rejections for ADJBP 0, noncanonical
  IBP and XCT. All 16 explicit JRST masks remain accepted.
- Four raw numeric word controls remain byte-exact.
- G3a replay: all 230 candidate comparisons pass on AAP and SIMH.
- 72 actual GCC -c objects retain the v143 hashes. All 20 runtime
  archives retain v142d hashes.
- Fast/full DAS, optimizer, DOBJ/DARC/DLINK integration, seven
  relative-layout and six phase-name/transport checks pass.
- Two independent source-bound rebase/object replays are identical.
  Ownership and inventory audits pass (809 scripts, 663 suites).

Two initial harness attempts used an incorrect object dictionary
key and then an incorrect assumption about the relocatable literal
placeholder. The accepted test checks the zero Y placeholder and
the explicit local RH18 addend separately.

## Native resident storage

Both native source snapshots build with the same KCC and linker.
All six DXR images pass format validation. Counts are decimal
36-bit words, with process totals including 1024 stack words.

| Image | v143 image | v144 image | BSS | v144 process |
| --- | ---: | ---: | ---: | ---: |
| DAS | 378 | 378 | 0 | 1402 |
| DAS1 | 14856 | 14856 | 835 | 16715 |
| DAS2 | 13386 | 13383 | 637 | 15044 |

DAS2 saves three resident image words. Existing strict image
ceilings (14336/12800 words) remain unmet, and DAS1 still exceeds
the 16384-word process gate by 331 words. No gate was relaxed.
No native guest execution or physical hardware qualification.

## Remaining G3 work

G3b1 complete in the stated encoding and strict-policy domain.
G3b2 must fix confirmed operand parser defects: invalid accumulator
tokens (20, 8, bogus) silently encode AC0, literal suffix (2) loses
the index, and arbitrary trailing literal text is ignored. Investigate
full operand validation, literal and alias resolution, field widths,
POINT and BYTE before G3c relocation/link review. Do not treat
v144's table-spelling probe as qualification of these domains.

Evidence: HOME/tmp/gcc-task-g3-encoding-v144.IEMt626D.
Manifests in pdp10-testkit/manifests:
PDP6-GCC-DAS-BASE-ENCODING-REPLAY-20261205-V144.json
PDP6-GCC-DAS-ENCODING-REBASE-20261205-V144.json
PDP6-GCC-DAS-OPTIMIZER-REPLAY-20261205-V144.json

DAS source SHA256:
f02b4615b5978c0dbc0d70a377cd599494083a6514d507425d450042e690ef84
DAS SHA256:
58dfb9faaf4fa9ea6ff45b70099193963ffd3c1b8f1918723b769ab05955f6eb
DAS2 SHA256:
320d2b4e83ef570bb125ccd185ba9d3c0acb4c1a6b7feed94e63a11dab25c542
Rebase SHA256:
cedafc245f39cadf36813d15c13cd86671b7cbf29e8fed3a0f7a7fb004b9595e

No production installation, commit, or DAIMOS implementation
change. G3b2/G3c and G4-G7 remain open.
source_complete=false, deployment_ready=false.
