# DSH variable range lookup and list parser (V85)

Private V84-derived minimal candidate. The variable-name range lookup
copies only significant SIXBIT digits with paired byte pointers, clears
its last packed word for canonical padding, and tail-calls the shared
native variable getter. It reuses the existing 12-word variable scratch
instead of a fixed name object on the stack. The private expansion
caller supplies nonnull counted input and owns the scratch; no borrowed
scratch value is live across this lookup. A miss can overwrite scratch,
so this is not a new public variable API. Empty, reversed, negative and
out-of-range spans return no value. The state table, export and allocator
contracts are unchanged. Existing fixed-object GET/SET/UNSET callers
remain unchanged. Native helper31 TEXT, expansion285->250 TEXT;
combined variable+expansion TEXT515->511. The original 17-word local
range helper frame disappears; common getter frame remains.

Native GCC and KCC SIMH old/new range fixture PASS, 750 lookup cases
cover all six start alignments, lengths through64, hits and misses,
poisoned scratch and input sentinels, plus three invalid ranges. Matched
GCC AAP whole fixture3568516->2445646 instructions (-31.46%).

Parser returns the already committed list when a trailing separator is
followed by EOF/stop; no rediscovery of committed root from its header.
When another command has been parsed, its root follows the committed
root. Remove redundant EOF checks at stop-test sites; dsh_at_stop
already handles EOF before accessing the cursor. Preserve all error
positions, reservation order, grammar and packed IR. Combined parser
1700->1684 list->1678 stop. Full actual V83 validator/parser matrix:
166867 host cases,32955 parsed,59909 relocated subtrees,362773 negative
checks, GCC SIMH/AAP PASS. Matched whole parser fixture V83=2086952,
V84=2088918,V85=2087879 (+0.044% vs V83, -0.050% vs V84). Small
remaining parser benchmark regression; no whole-shell timing claim.

| Measure | V84 | V85 |
|---|---:|---:|
| Parser TEXT | 1700 | 1678 |
| Pinned parser window | 1703 | 1681 |
| Image octal | 017267 | 017261 |
| BSS octal | 003610 | 003562 |
| Initial VM words | 10831 | 10803 |
| PS logical VM | 12288 | 12288 |

Net -28 initial including2 folding/layout; deficit563 to10240.
Since V83 -162, since V54 -1222. Both normal and STRIP manifest
pairs valid, equal size and distinct archive-order identities.
Normal/GCC kernel and STRIP/KCC kernel minimal120/120 each, CLEAN.
PS not a peak bound. No reduced language limits or stack reserve.
Exact replay layered over V79/V81/V83 in testkit/dsh-v85-replay-
20261208 verifies all four original SHA256 hashes, no original scratch
needed. Matching tools still required.
Normal DXR e9e1aa1031e26289d11b62d6028c09c007ff63572eedbd66c17bb73e00a91e89
Normal bundle 475fe23fd8e3dd6cb524da2cc47ff049a30791baeccc0eaf99e96b7d8f830d86
STRIP DXR a32d21228e498097437c306ec0a7e6572c25137897f0504d38b6242ce6a10020
STRIP bundle d177b5c10b2e7dda617e6e754e4bbd01cf2cdc40d676a79612e0a4d1a06dc852

Testkit tests/experiments/daimos-dsh-{var-range,var-range-test,
expansion,parser-list,range-link}-20261208-v85.* as applicable;
reuse actual V83 validator matrix. Evidence HOME/tmp/
dsh-range-v85.Ucobby, dsh-range-link-v85.ses8w42x,
dlink-strip-dsh-v76.fiok88h_, dsh-var-range-test-v85.gAT7x4,
dsh-validator-test-v83.GiHV7W, dsh-v85-replay.osbz5vpb,
dlink-strip-dsh-v76.odxluvif, edcore-dsh-live-v4-gcc-off.BEbJ95,
edcore-dsh-live-v4-kcc-off.u8oKFD.

V54 remains accepted. Full pressure, native KCC shell, standard,
no-reload observation and production integration remain open.
No install or commit.
