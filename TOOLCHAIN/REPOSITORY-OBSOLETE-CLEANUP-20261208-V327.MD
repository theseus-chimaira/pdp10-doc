# Cross-repository obsolete-component cleanup v327

All sixteen checkouts under HOME/git inventoried. Inspect explicitly old,
archived and superseded paths, build/registration references, current
ownership, and concurrent working-tree changes before deleting. Do not
classify a supported variant as obsolete solely because of its age.

## Completed deletions

| Repository | Deleted files | Change |
|---|---:|---|
| das | 4 | Native phase-chain and oversized monolithic source wrappers; obsolete native build and help targets |
| daimos-testkit | 29 | 26 historical-only archived files; three obsolete native DAS chain fixture/runner files |
| pdp10-testkit | 9 | Four obsolete native phase-chain test scripts; five superseded ownership ledgers |
| ts10 | 20 | Unbuilt old MBA, UBA and PDP-10 source trees |
| Total | 62 | Current trees only; Git history unchanged |

DAS commits 7f470db and predecessor 3966f0d published; testkit
1be6faed; daimos-testkit 46f2793; TS10 deletion commit 3f82cdf.
The TS10 remote had a concurrent build-script consolidation
06027b4, unrelated to the removed source trees. Merge it normally
rather than overwriting the remote.

Native DAS/DOVL02 is the single public native build. Preserve host
DAS2 and the independent phase/encoding code still exercised by
current tests. The replacement registered native overlay test checks
the actual public pair, and the source packer verifies the final
manifest and 14336-word user extent. Host DAS suite 18/18 and native
overlay 1/1 PASS. Test using the committed DAS source plus cleanup,
not the separate in-progress overlay changes. Update the old compiler
dependency regression to select KCC explicitly and monitor actual
generated kernel/overlay outputs; PASS. Script ownership audit:
1348 scripts, 0 issues. TS10 full builds with and without old trees
have byte-identical stripped executables, SHA256
b0a262788f935816ae1e9c3df972692f0d4b81928f006f302ce1957e12be564a.
No installation or compiler binary changes.

## Scope boundary

The other checkouts were inventoried, not subjected to an exhaustive
semantic dead-code proof. Do not delete independent emulator backends,
native KCC or the KCC-ABI libc merely because GCC is the primary
cross compiler. Retain the native-image parser used by nine earlier
hash-bound G3 replay scripts. Historical manifests and scripts needed
by unfinished Phase G remain until their dependencies are replaced.
The upstream PCjs non-PDP-10 old tools lie outside the sparse PDP-10
checkout; reference and unrelated upstream code is not retired by this
cleanup. No deletion of independent ongoing DSH/DAS/other work.
No full OS or compiler regression sweep or KA10 integration.

Evidence: HOME/tmp/pdp10-obsolete-cleanup-v327.BBU8GQMz.
