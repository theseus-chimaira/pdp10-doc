# GCC PDP-6 G3c3b: named TEXT relocation remapping (v155)

## Correctness

A named TEXT relocation formerly mapped the defining symbol first,
then added its displacement. Folding can remove intervening words
or map the destination into a different object, making that arithmetic
incorrect. The reproduced imported anchor+5 resolved to 01006,
whereas its equivalent local relocation resolved to 01004.

With an active fold plan, the host linker now combines the original
TEXT symbol offset and signed addend before applying the existing
text_address mapping. The section-end offset is permitted. Targets
outside the original TEXT section are rejected consistently with
local TEXT relocations. Ordinary links and non-TEXT relocations
retain their existing arithmetic. No new native memory or object
format requirements. DOBJ3 fold plans remain unsupported.

## Qualification

- 336 exact-image fold cases covering same/cross-object remapping,
  four defining symbol positions, seven target positions, LH/RH,
  three bases and symbol maps. 160 incorrect old results reproduced.
- 56 exact MRES package/bitmap cases; two out-of-range controls.
- 12 candidate AAP/SIMH result comparisons, including actual target
  dereferences, with old incorrect guest results reproduced.
- Existing P10FOLD/DLINK exact contract and v1141 local identity
  regression pass. The outdated zero-base paired LH/RH test now
  requires rejection, then verifies fixed-base fields and zero map.
- WORD36, LH18, DOBJ1/2/3, archive integration and relocated driver
  regressions pass. 80 positive archive cells and 40 negative links.
- 1398 previous linked images independently reconstructed unchanged,
  72 GCC-generated objects and 20 archive hashes unchanged.
  Two byte-identical source-bound acceptance ledgers.
- Native DLINK executable rebuilt byte-identically to v154.
  No native DAS changes or size optimization.

## Scope

G3c3b closes the named TEXT fold addend repair, not all relocation
and optional output coverage. Remaining producer/consumer inventory,
absolute import maps, optional image modes and G4-G7 remain open.
No production installation, commit or booted native guest acceptance.
source_complete=false, deployment_ready=false.

Evidence: HOME/tmp/gcc-task-g3-fold-v155.ktvg4o7p.
Ledger: PDP6-GCC-DLINK-FOLD-ADDEND-REBASE-20261205-V155.json.
SHA256: b94d0362c63bf5efad8baea09189ded7e2d85cee1fda9d754ce6e524bb41f6b4.
