# PDP-6 GCC O2 optimization results

Date: 2026-12-13

The O2 optimization campaign is closed. The qualified candidate is now
committed on master and installed in the local development toolchain. This
is not a universal correctness or full production qualification claim.
The reference is the consolidated installed compiler V2274. RAM is the
primary objective; execution time and peak stack are independently checked
per profile. Relative ranks are diagnostic, not acceptance gates, as stated
in the existing optimization policy clarification.

## Policy clarification (2026-12-14)

For equal linked resident word counts, both O2 and Os prefer the
faster independently qualified alternative, regardless of which level
originally generated it. Existing absolute size, timing, peak-stack,
semantic, ABI and physical transaction constraints remain unchanged.
Relative ranks alone are not rejection gates. See the equal-size speed
tie-break in GCC-PDP6-PHASE-H-ADDRESSING.MD.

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


## Reopened O2 campaign: completed 2026-12-14

The independently qualified O2 and Os improvements and the pointer
subtraction correctness fix are consolidated on the previous installed
Os commit `f2ce65ffb7ea600c16630b25a299ce9de7c85f01`. The final local
skip-pair fold accepts a shared sibling call at O2, retaining the
existing Os ordinary-call/return guard. It saves eight words and 400
ticks across four Stack Pointer Insert profiles without changing peak
stack. No measured O2 timing deficit remains in either assembler mode.

| Measure against previous installed compiler | nofold | legacy |
| --- | ---: | ---: |
| Changed O2 objects | 142 | 142 |
| O2 linked resident word delta | -1150 | -1155 |
| O2 execution tick delta | -5070078802 | -5070224190 |
| O2 summed peak stack word delta | -20 | -20 |
| Changed Os objects | 84 | 84 |
| Os linked resident word delta | -326 | -324 |
| Os execution tick delta | -98815180 | -98918170 |
| Absolute measured losses | 0 | 0 |
| Relative O2 timing deficits | 0/256 | 0/256 |
| Relative Os size deficits | 53/256 | 53/256 |
| Os size gap (words) | 178 | 179 |

H1024 nofold EXACT532/REUSED492; legacy EXACT532/REUSED488/PASS4.
G462 identical462, canonical DAS4/4, existing V202/V203 observer16/16
(256 intervals, 792 requests), reload8/8, V373 expected negative8 and
corrected8, shared-return8/8, immediate checks8/8, pointer subtraction
48/48, sibling replay36 paired profiles/144 executions identical.
EXACT and REUSED are verified object-bound reuse, not fresh execution.

Commit `431089a80f22923a6864af655b54e6add4a9d361` pushed to master,
verified by remote ref. All seven source overlays match the commit.
The exact qualified cc1 is installed; all other prefix files remain
unchanged. Installed driver O2/Os smoke passes. Isolated release
worktree avoids disturbing concurrent local source-name cleanup; the
original dirty master checkout remains at its old HEAD until reconciled.
Evidence: HOME/tmp/gcc-o2-local-tail-check-pair.B9YU0VI4 (manifest,
combined patch, matrix reports, install.log, prior binary backup).
Manifest SHA256 `c609bf6c421c4840b124ff48b0d9cb2c94f142f005255b5fa85eca4fa0eb222c`.
Installed cc1 SHA256 `f9c50a0bbb874759c71bea47817942fd77f43b9c54a5ec2602cda2fe97aa0f55`.
This closes the O2 optimization objective, not the independent KCC,
cross-CPU, outstanding direct physical-access or clean full-build
production qualification. Continue Os under the equal-size speed and
lower-stack preference; preserve all absolute gates.

## Private O2 rank closure after Os improvements (2026-12-15)

The subsequent Os campaign introduced 84 relative O2 timing deficits
without an absolute O2 regression. The private follow-up O2 campaign
now closes all of these deficits in both H1024 assembler modes.
The final change reuses the forward-error-chain layout for an exact
in-place word complement, two guard predecessors and a final bare
return. It keeps both successful guards contiguous, preserving
all memory operations. Four Mixed Stride profiles each save 169200
model ticks at unchanged resident size and peak stack.

Compared with the preceding private candidate, both H1024 modes
pass, all 462 frozen assemblies are unchanged, and there are no
absolute cost losses. Canonical DAS4/4, existing physical observer
16/16, directed72, eight expected negative and eight corrected
field-offset tests, and 36 paired sibling-call profiles pass.
O2 timing deficits are zero in all 256 comparisons per mode.
Relative Os size deficits remain 32 (233 words nofold, 232 legacy),
with four stack deficits (six words). At equal resident size and
without a conflicting stack advantage, Os has ten timing deficits
in nofold and eight in legacy. Four stack-priority conflicts remain.
The next task is Os size reduction; retain every absolute gate.
This is private matrix qualification, not canonical source promotion,
installation or broader CPU and physical-access qualification.
