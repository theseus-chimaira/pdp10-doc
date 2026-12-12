# DSH C simplification V303

Private branch experiment/dsh-v303-c-simplify-20261210-v1,
commit c6bb078f on V299 603ebc8e. Continue V302 redundancy audit;
no additional DSH assembly, feature removal, ABI/resource change or
KCORE modification. V300/V301 frame experiments remain separate.

## Selected changes

- Monolithic GCC minimal startup executes classify and apply in one
  function through internal always-inline phases. Keep the two exported
  phases for the overlay initializer and other profiles. Classification
  still precedes environment imports and allocation. Environment import
  uses a bounded countdown.
- Worker unpack admits the fixed17-word non-final chunks directly,
  validates the final variable length exactly, and uses the admitted
  total payload count for the copying pass. No mutation before complete
  admission; retain contiguity, wire format, failure and size limits.
- Shared alias allocation/publication costs8 additional TEXT words;
  reject before behavioral qualification. Direct EXPORT descriptor flag
  update would change allocation-failure behavior; not attempted.

Exact V299 controls: executor6566 and initializer336 TEXT. Alias6574;
separate final-chunk copy6573; total-copy6560; cleaned signed bounds and
unused local removal6559. Initializer countdown334, inline apply315,
inline both298, combined296. Normal source build image11060 (47 saved
vs V299), TEXT11054, BSS1164, initial13264. Rebuilt affected objects
byte-identical to selected experiment. Standard000 build image11951,
BSS1116, initial14107, compile/link only. Existing V300/V301 passes
reapplied to new compiler outputs; net37 linked words vs V301, not47
because frame-sharing opportunities change. Fixed reserve1451 image10570,
BSS1664, initial13274. Retune reserve1488 image10570, TEXT10564,
BSS1701, initial13311. Exact replay of frozen inputs matches DXR
SHA256 f4a8e5e1dd6132e4070847632aff8d887874edf373f91891b5df01b2331f589f.

## Qualification

Existing V262 host runner (V228 snapshot/worker admission and V202
RUN/EXEC matrix): PASS, all4225 pairs (3847 accepted), no new verifier.
Both V245 independent pressure cases11 PASS, BRK13654/live342/VM14336/
SP13020,883 heap returns each, no invalid observer diagnostics. V301
BRK13669; actual peak improvement15 despite37 code words saved.
Profile/startup existing56 native probes PASS, including pipeline
builtins/functions, background groups/SOURCE and substitutions.
PS samples13312 are not high water. Remaining1366 raw words to12KW,
342 to13KW; actual mapped peak still14KW. No full release/physical,
standard runtime or overlay acceptance. No install or merge.

Evidence HOME/tmp/dsh-simplify-20261210-v303.iRUHHt; host logs,
source-build, standard-build, clean-v303/retune and replay-v303.
Pressure logs HOME/tmp/edcore-dsh-live-v4-gcc-off.p7tyQF and .l5mBhi;
profile HOME/tmp/edcore-dsh-live-v4-gcc-off.1n8zD2. Research database,
variant generator, source patch, input hashes and replay in
DAIMOS tools research/p10super-v303/. No new tests framework.
Next investigate larger C-side structural redundancy and actual live
payload rather than repeated small metadata/layout changes.
