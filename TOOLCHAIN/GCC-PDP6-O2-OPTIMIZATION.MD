# PDP-6 GCC O2 optimization results

Date: 2026-12-13

The O2 optimization campaign is closed. The qualified candidate is now
committed on master and installed in the local development toolchain. This
is not a universal correctness or full production qualification claim.
The reference is the consolidated installed compiler V2274. RAM is the
primary objective; execution time and peak stack are independently checked
per profile. Relative ranks are diagnostic, not acceptance gates, as stated
in the existing optimization policy clarification.

## Results

| Measure | nofold | legacy |
| --- | ---: | ---: |
| Resident image word delta | -1466 | -1472 |
| Execution tick delta | -484287034 | -483623949 |
| Peak stack word delta | -10 | -10 |
| Changed O2 objects | 174 | 174 |
| Absolute per-profile losses | 0 | 0 |
| Relative O2 timing deficits | 8/256 | 8/256 |
| Positive O2 timing gap | 124228 | 124228 |
| Relative Os size deficits | 108/256 | 108/256 |
| Positive Os size gap (words) | 1075 | 1083 |

Deltas are sums across independent measured profiles, not savings in one
loaded program. O0, O1 and Os objects are unchanged relative to V2274.
The higher relative Os deficit arises from improvements to O2, not from
absolute Os regressions. Do not remove qualified O2 improvements to restore
relative Os rank.

The remaining O2 timing deficits are Stack Pointer Insert (four profiles,
62520 ticks) and Packed QI Array (four profiles, 61708 ticks). These are
retained as diagnostics; no further O2 rank closure is required.

## Qualified optimization mechanisms

The cumulative candidate includes raw paired-word shifts, shared crossing
loads, bounded selector and affine-product reuse, local constant placement,
short forward result-chain layout, redundant scalar extension elimination,
and postallocation register-copy elimination. The final change generalizes
the established forward constant-result check chain to three incoming
check edges. Existing semantic constraints and target instruction patterns
are retained. The final change improves 32 objects by four resident words
and 281820 ticks in each assembler mode, without a stack increase.

## Evidence and limits

H1024: nofold {'EXACT': 536, 'REUSED': 488}; legacy {'EXACT': 536, 'PASS': 32, 'REUSED': 456}. EXACT and REUSED identify
verified identical results, rather than fresh execution of every cell.
G462: all 462 assemblies identical to the immediately preceding candidate;
its four earlier changed movement assemblies retain their exact H1024 object
bindings in both assembler modes. Canonical DAS reproduced all 32 newly
changed objects. Reload 8/8 and V373 16/16 passed. All 16 V202/V203 O2/Os
transaction fixture objects remain identical to their preceding qualified
objects in both modes.

Source base: `1dba590dd8a94c91518fae1394b227726e9fca17`.

Candidate cc1 SHA256: `2fd4e9988aad0a75103ff5479b4a106d74b5483f910276694a4fbb7f42b2fbf0`.

Cumulative patch SHA256: `d76d2ae6177c43cfb631bc14d2b1899c002d45010c120aacfbee92c8d7fd662e`.

The cumulative patch was checked against the original source commit in an
isolated Git index. Concurrent source-name changes remain uncommitted; their overlapping
working-tree changes were reconciled with the O2 commit. The installed
cc1 is the exact qualified binary; the remaining prefix files are unchanged. Applicable fresh physical halfword and
successor observation, V899 and dynamic-array observations, independent KCC
and cross-CPU qualification remain open. Closing the O2 optimization campaign
does not waive any production acceptance gate.

## Integration and installation

Compiler master commit: `38f5c14b73125ff82871a9562dbcff87660d3aa4` (pushed). The O2 branch was
fast-forward merged into master. All six modified committed files are
byte-identical to the qualified source overlays. The concurrent local
renames are not part of this commit. No clean full-toolchain rebuild of
the renamed working tree is claimed.

Installed cc1 SHA256: `2fd4e9988aad0a75103ff5479b4a106d74b5483f910276694a4fbb7f42b2fbf0`.
Previous cc1 SHA256: `90d0bf0d8e4ede9def9aef35450b48dee710f389488a7889b58e428ed5c637a4`.
Only cc1 was replaced. All 8904 other regular
non-symlink prefix files were verified unchanged. Post-install reload
8/8 and V373 16/16 passed with the installed compiler. The previous
compiler is backed up locally. No acceptance gate has been waived.
