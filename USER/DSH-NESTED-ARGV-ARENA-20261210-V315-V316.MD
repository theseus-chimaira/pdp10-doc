# DSH 12KW census and nested argument arena V315/V316

Private C experiments on V314. No new handwritten ASM, toolchain,
kernel, resource-limit or stack-reserve change.

V315 reduces the fixed reserve612->409 with identical C source.
Image10623/BSS625, initial12288. Both V245 cases11 PASS, BRK12471,
external live183, VM13312, SP12108,891 returns, min lower free7.
PS after completion reports12288 but misses the mapped peak.

V316 replaces24 local payload words per command plus exclusive120
main extension with one312-word main-owned LIFO arena. Each nested
command saves a mark and owns its allocated suffix; fallback remains
individual heap records, released through common cleanup. Arena holes
die with the frame. Active records never move. Structure50->26 words.
Image10587 (-36), TEXT9501, BSS661, fixed reserve445 plus1080 reclaimed
startup words, initial12288. Exact independent replay SHA256
3b68d15fb9dcb5b0f9ddae76869de271905953f7cb8776e32eed37c4a3440413.

Both V245 cases11 PASS, BRK12341, external live53, mapped peak13312,
SP12204,871 stable returns, min lower free25, no invalid diagnostics.
At BRK peak71 lower words free in3 holes, largest45. Parser growth
52 payload+1 header accounts for all53 external words at peak.
Profile57 PASS, BRK/VM12288, external live0, SP11990,866 returns.
Observed stack margin84 vs180 in V315. No maximum-depth guarantee.
79 native checks PASS; the 12KW target is still not reached under
both maximum-pressure fixtures.

Next examine allocator fragmentation and parser relocation rather than
larger stack buffers; existing V243 historical allocator variants
did not show a mapped benefit on the old allocation topology.
No new verifier. Existing Policy coverage of startup reachability,
mutable private DATA execution and swap must be established before
integration. Full-depth/refusal/other-profile and release qualification
remain open. V303 source c6bb078f unchanged; no install or merge.

Research sources, scripts, TSV and SQLite evidence in
daimos-tools/research/p10super-v315-v316/.
Evidence HOME/tmp/dsh-12kw-census-20261210-v315.ncrXi1 and
HOME/tmp/dsh-argv-arena-20261210-v316.KBTI8T.
