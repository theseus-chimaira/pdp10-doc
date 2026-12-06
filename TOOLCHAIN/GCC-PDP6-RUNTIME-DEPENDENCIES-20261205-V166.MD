# GCC PDP-6 runtime dependency and operand review (G4b2, v166)

## Exact extraction and relocation

All 263 shipped runtime member instances independently selected
through their archive indexes, using synthetic HALT/address-reference
roots naming each member's exports. The 220 libgcc instances use
their own architecture/ABI; each of the 43 optional instances uses
both base and PDP-6 libgcc, for 306 profile cases. The root is a
link fixture, not a call harness.

Independent DOBJ1 oracle resolves required imports in member/index
order, computes TEXT/DATA/BSS layout, applies RH18 relocations,
constructs DXR2 headers and load bitmaps, and derives the complete
symbol map. Actual v163 DLINK matches every expected image and map
at bases 0 and 020: 612 exact link cases. Each selected member is
first extracted in its test. Provider choices preserve the selected
ABI and avoid conflicting optional stdio versions. The console
adapter uses stdio v2 and an explicitly synthetic absolute address
0700000 for dsys_writechar, not an actual monitor execution claim.
Four links without that external service correctly reject.

All 19 imported names accounted for. The only external service
not supplied by the archives is dsys_writechar. Transitive member
selection, definition and relocation edges are recorded per case.
No implementation change or fresh guest execution.

## Control and operand review

All 464 PUSHJ sites classified: 333 local, 127 imported, four
indexed sink callbacks (stdio v2/v3 native71 and raw72). Callback
source and emitted context identify the non-null sink check,
context load and PUSHJ through AC4. Callback execution/ABI
semantics belong to G4c. All 496 POPJ sites use the expected
stack register and zero address operand.

3646 direct local control targets are instruction-classified.
227 direct symbolic control sites are checked against selected
exported instruction offsets in the link profiles, except the
explicitly external OS service. The 26 AOJ never-branch increment
sites are distinguished from transfers. Four HALT sites are
terminal, not ordinary JRST targets.

177 opcode/semantic operand/address categories use ordinary
immediate, known absolute AC/core, dynamic or relocated word,
and special families. All 121 observed numeric instruction
opcodes have existing sample evidence. All candidate ordinary
fixed-form keys have corresponding samples; for dynamic/relocated
word addresses, both possible AC/core residencies are retained.
These are finite sample associations, not a proof of dynamic
operand residency, price formulas, full control reachability,
skip/fallthrough behaviour, or all special instruction semantics.

## Reproducibility and next task

Two complete link/oracle runs produced identical manifests.
G4b2 closes bounded dependency/extraction and static operand
classification. G4c must bind actual semantic evidence to every
member identity and supported body, including callback behaviour,
exceptional and terminal paths, and previously unexercised members.
G5 retains the semantic and dynamic pricing obligations.
G2 parent, G6 and G7 remain open.

DAS size deferred. No production installation or commit.
source_complete=false, deployment_ready=false.

Replay:
  tools/audit-gcc-pdp6-runtime-deps-v166.py
  --git-root HOME/git
  --prefix HOME/tmp/gcc-task-g3-darc-index-v163.cOw3KFE6/prefix-v163
  --work NEW_DIRECTORY --output NEW_MANIFEST

Evidence: HOME/tmp/gcc-task-g4-deps-v166.BVTDwHVs.
Manifest: PDP6-GCC-RUNTIME-DEPENDENCIES-20261205-V166.json.
SHA256: 148976b1b457c408736a7023d4f6e7bd0147e7a2b628b6d0e61f324565412c28.
