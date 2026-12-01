# GCC/KCC mixed C99 linkage

Date: 2026-12-01. Installed GCC 41fad5df, KCC f0e89fd.
Testkit 2473fd51. No compiler or ABI modification.

## Scope and method

The registered c99-mixed-linkage-v1 checker reuses the existing
C99 universal-character-identifier, long ASCII identifier and
external-inline linkage sources. Each translation unit is compiled
independently by its assigned compiler. The installed assembler,
linker and simulator execute the linked program. No adapters,
symbol renaming or compiler-private stream interchange are used.

Both homogeneous-provider call directions and both heterogeneous-
provider assignments are covered, using 11 local CPU/ISA profiles
across PDP-6, KA10, KI10 and KS10. UCN tests cover GCC O0/O1/O2/Os
paired with KCC -n/-O. ASCII and inline tests use O0/-n and O2/-O.
These are paired selections, not a complete optimization Cartesian
product.

## Acceptance

- UCN identifiers: 176/176 mixed profiles pass.
- Long ASCII identifiers: 88/88 pass.
- ISO C99 external inline: 88/88 pass.
- All 176 missing-provider and duplicate-provider link controls
  reject with their required diagnostics.
- The installed cc1, KCC, DAS and dlink hashes match before and
  after the tests. The evidence manifest records all four hashes,
  source and assembly hashes and individual outcomes.
- Inventory and script ownership audits pass.

The measured mixed UCN linkage closes the earlier unverified
interoperability item in GCC-C99-UCN-20261201-V1.MD and
KCC-FREESTANDING-C99-20261201-V1.MD. The latter's v66t observations
remain historical evidence. This does not establish general
interoperability of every data layout or calling convention.

The 86 sources in shared C99 manifest v9 have previous GCC
passing evidence for all 44 profiles each. No fresh full shared
matrix or testkit sweep was performed. The prior 1317-key failure
reconciliation remains unchanged.

## Extended-address prerequisites

The installed GCC/DAS static-pointer object checker passes all four
optimization profiles, including 13 static global relocations,
null BSS and code literal checks. Independent KL10B paging tests
pass positive and negative controls. The global ISA checker passes
92 instruction assertions and 20 physical memory observations.

The existing extended-link test passes its XMOVEI encoding,
strict-base rejection and local linking prerequisites, then fails
because installed dlink does not recognize --extended. The
historical host-only P10X implementation described in
KL10B-EXTENDED-EXECUTION-20261124-V56O.MD is not present in the
current daimos-tools HEAD. Recover or restore that capability
without changing local DXR behavior before further extended C
runtime acceptance. No linker or assembler changes were made.

Raw Unicode input, full C99 conformance, extended C execution and
peak memory/performance remain unverified.

Evidence:
pdp10-testkit/manifests/PDP10-C99-MIXED-LINKAGE-20261201-v1.tsv.
Raw evidence: $HOME/tmp/gcc-kcc-mixed-ucn-v1.nqbxAy.
