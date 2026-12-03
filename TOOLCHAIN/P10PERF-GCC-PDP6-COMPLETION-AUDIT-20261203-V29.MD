# PDP-6 GCC completion audit v29

Testkit f48cb4fe. Reviewed GCC bc12e190 with the existing uncommitted
native subtraction/division changes, following v28. No new GCC code
or optimization changes. This is a bounded integration audit, not a
completed deployment certification.

## Refreshed form inventory

The v2 lexical inventory was rerun on all 920 v28 archived assembly
files. The GCC lexical set remains 236 names. The generated assembly
contains 143 names (previously 121); none are missing from the combined
lexical inventory. The 19 named exclusions and terminal HALT review
remain valid for the reviewed source guards. The new V2 review ledger
binds current source hashes, including runtime/assembler/linker sources;
its exclusions do not certify every path in those files.

The v7 audit reuses the v1-v6 finite-model validators with an explicit
review-file argument. Old entrypoints retain their old review defaults.
It also regenerates and checks the actual retained assembly inventory.

| Check | Result |
| --- | ---: |
| Eligible lexical/dynamic mnemonic cases | 221 |
| Eligible distinct numeric opcodes | 220 |
| Ordinary fixed-address forms sampled | 1324/1324 |
| Special mnemonic cases formula-validated | 32 |
| Special sample-only cases | 0 |
| Observed complete semantic cells | 920/920 |
| Observed priced intervals | 4516882 |
| Observed numeric opcodes | 149 |
| Observed unpriced intervals | 0 |

Three executed numeric opcodes lie outside the eligible lexical set:
345 AOJGE (88 intervals), 346 AOJN (64), 616 TDNN (138). They remain
explicitly reported as numeric observations rather than hidden by
expanding the lexical set. Each of the two AOJ opcodes has 304 exact
special-domain formula samples; TDNN has all eight ordinary fixed forms
sampled (36 sample rows). All observed numeric opcodes have samples.
The reviewed known DAS rewrite opcode set also has no unsampled member.
This does not prove complete dynamic mnemonic or raw encoding closure.

## Actual runtime archive selection

The old assembly inventory and numeric profiles could not establish
which archive members were actually linked. Symbol names alone are
insufficient: an explicitly supplied object can provide the same name.

The v7 checker parses the DOBJ1/DARC1 files, checks archive index
definitions and replays the ordinary DLINK extraction order (explicit
objects, libc, libgcc). It independently computes section bases, global
symbol addresses and RH18/LH18 relocations. All 920 retained link maps
and non-folded fixed-base DXR2 images match exactly, including all
initialized words. No alternate linker configuration is certified.

| Archive | Members | Extracted in suite | Text words in archive |
| --- | ---: | ---: | ---: |
| libgcc | 56 | 13 | 2491 |
| libc | 13 | 0 | 886 |

Extracted libgcc members: __main; the combined div/mod DI member;
__fixsfsi; __fixdfsi; __floatsidf; __cmpdf2; %BADL6, %BADL7, %BADL8;
the combined __adddf3/__subdf3 member; __negdf2; __muldf3; __divdf3.
Abort and memset definitions in maps are provided by explicit support
objects, not archive extraction. A linked member is not necessarily
executed. Unextracted members may include tables, target-specific
helpers, unused compatibility entries or necessary untested functions.
The report records every archive member, symbol, text-word count,
link frequency and raw unsampled text-word candidates. Literal pools
and tables occur in TEXT, so raw bit patterns are not classified as
instructions merely because they occupy a text section. No unsampled
executed opcode was found. Archive-wide reachability remains open.

The current archive hashes are recorded; the exact image replay also
checks the selected members against the actual artifacts. The original
run did not bind every unselected libgcc member by its own hash. This
audit is therefore not a historical proof of unselected member bytes.

## Remaining mandatory cost and deployment work

The reviewed consumer ledger distinguishes expression prices from GCC
heuristics and expansion choices. Do not equate BRANCH_COST or the
incremental CONST_COSTS literal-pool penalty with instruction ticks.
Remaining ordinary consumer work: register-move/paired allocation
normalization, address-cost units, compare and branch alternatives,
remaining explicit native-byte/address/pointer and normalization UNSPEC
forms, DF runtime and 72-bit arithmetic prices. Validate natural use
and retain unsupported-form fallbacks rather than inventing prices.
The bounded block/stack policy and ordinary expression pricing already
completed should not be reopened solely for speculative optimization.

Next validate the required runtime members, including real archive
extraction without support-object shadowing, and supported target/ABI
options; classify nonrequired members explicitly. Finish the remaining
cost consumers and dynamic encoding review as a bounded group. Then
integrate the outstanding arithmetic changes, build clean compiler and
runtime sources, run the complete semantic matrix and install only
after the deployment gate is satisfied. KA10 remains deferred.

## Evidence and gate behavior

Evidence: HOME/tmp/gcc-pdp6-close-v29.XlurdVui.
Retained run: HOME/tmp/gcc-pdp6-extension-v28.3pyTDU2P/
candidate-profile-v28-aap-v1. No new guest execution is claimed.

Review ledger SHA256:
cb0263960e3917cb9dddc04674c320872df0383ba3c95e08a95ae931b3917141
Source inventory SHA256:
f4eaa9c6ec5e3438fdf26c64646ba575c0f6fdd599bbf84e6b1c7046360046f5
Final audit JSON SHA256:
29cb16ffe1ad3f1160518b674696a9498ea12c916ffd31804210c756b882337f
Ordered link-image digest:
96f577cbb5f7dcf90fd7c2c185f89c3c01e7c2504fab0df2c2ad47d1dfd26f80
libgcc SHA256:
afeb6d6357e2065027fe1ca3e975f3f62fa657d31551ad524c72b57f516679c9
libc SHA256:
c45afd2b2d1c14a4d1dc16089a777a8ff79c08c72e11d727277421d4fe2ebfef

Report-only audit succeeds for the reviewed snapshot. Strict final
invocation writes the report and returns 1 (not ready). A stale assembly
inventory returns 2 with no report; a corrupted DARC index and truncated
DOBJ section are rejected. Script ownership: 706 scripts, zero issues.
No installed-tool or DAIMOS source change, no push.
Deployment remains NOT READY.
