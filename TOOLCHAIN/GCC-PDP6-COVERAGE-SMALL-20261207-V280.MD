# PDP-6 GCC coverage small-block reconciliation v280

The frozen v277 compiler is unchanged. This completed work classifies
small failures from the report-only v279 coverage run, not the remaining
G2/G5 qualification. No installation or commit was performed.

## Findings and correction

- Four control printer probes used historical generated peephole codes
  560 and 562. The same stable MD identities now select codes 622 and
  624 (AOJA and SOJA). The old probe called get_insn_template with a
  null insn on an unrelated current dynamic output row. That abort is
  a diagnostic-harness error, not a demonstrated natural compiler ICE.
  The v280 audit resolves rows by stable identity and exact reviewed
  successors, checks alternatives, and repeats all 122 cases per
  profile. All 488 current cases and four complete DOBJ outputs match
  the historical independently encoded v261 reference.
- Four count profiles (3818 retained cases) have only lost comments;
  all four encoded objects are identical.
- Four logic profiles (16272 retained cases) have the same 36 changed
  sequences each. HRRZ became MOVE/SETZ in v265: the high half of a
  right-justified zero extraction is zero. Retain the original memory
  read. This is a known repair, not a new regression. The v265 strict
  and guest suite was replayed on v277: 464 printer cases, 32 guest
  groups and 64 AAP/SIMH outcomes (four intentional negative outcomes),
  all expected results pass. This does not claim exhaustive execution
  of every changed synthetic context or natural producer.
- Original anonymous IDs d9f577314529c049, da8bd3badb4483bb and
  b001e06cbff977f6 map to bfa4e5a805ecda67, a568397a99a91892 and
  1269213572795d22 respectively. The exact RTL shape is preserved,
  with an added disjoint-register alternative for code 424. Code 428
  is the corrected high-part-zero path, not its distinct lowpart
  extraction counterpart. Mapping does not close semantic obligations.

## Reproduction and limits

Registered manual test: test-gcc-pdp6-coverage-small-v280.py in
pdp10-testkit. It checks generated table and MD hashes, historical
manifest anchors and retained v279 artifact identities. The old run
and its failures remain immutable. The private evidence directory is
HOME/tmp/gcc-pdp6-small-blocks-v280.QzoYLNif; the final small-r2-v280.json
and subreg-v280.json are bound by the manifest below.

Manifest: PDP6-GCC-COVERAGE-SMALL-20261207-V280.json
SHA256: 609b1e0e12e099444494f6c89f81b2d07ff42c34af37e596a189700f47890911.

The full script ownership audit has 36 unrelated unconnected scripts;
the new v280 tool is registered. The 1078 natural length observations
remain separate, and need finalized-length versus emitted-word
comparison; conservative default lengths are not all defects.
G2/G5-G7 remain open. No source_complete or deployment_ready claim.
