# DSH reserve census and one-shot startup reuse V304/V305

C-first research, V303 c6bb078f source unchanged. No new application
ASM, feature/limit change, KCORE or production integration.

## V304 actual live extents

Exact executor control6559 TEXT. Borrowed alias lookup6556, wildcard
scan6559, WHENCE6560, command-name6566, combined6564. No variants
selected or runtime-qualified. Earlier V258/V260/V266 constrain
further similar experiments. Record lifetime remains the same.

Existing V277/V244 observer's reserve traversal additionally logs free
extent counts without changing its checks or external BRK statistics.
Exact V303 distinct pressure11 PASS,883 matching stable observations.
At BRK13654: reserve1488, free33 in3 holes (largest14), external live342,
external free0. Combined live1797 including headers; maximum reserve
free with external BRK elevated41. Reducing fragmentation alone cannot
solve the old peak. These are sampled workload-specific logical data,
not physical or concurrent peak guarantees.

## V305 private startup storage reuse

Replace native heap192 TEXT with its existing C implementation plus
shared lazy initializer and registration of startup region after
successful dsh_start_prepare returns to main. Reclaim only explicit
initializer TEXT, 270 words, bounded by generated link labels (literal
pool remains outside). DOBJ inbound references from main only to the
startup entry and two boundaries; no initializer fold edges. Ordinary
non-PURE DXR, no shared file mapping. Existing V300/V301 transforms
reapplied, no new handwritten assembly.

| Variant | Image | BSS | Initial | Fixed reserve | Reclaimed |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| V303 |10570|1701|13311|1488|0|
| V305 fixed |10619|1701|13360|1488|270|
| V305 retuned |10619|1652|13311|1439|270|

Effective reserve1709 (+221 net). Existing V276 C occupancy model PASS
for ordinary two-pool behavior, not independent proof of registration.
Rebind existing observer to stable resident identity and validate both
lower disjoint ranges. Both distinct/repeated V245 cases11 PASS,
BRK13601/external live289/VM14336/SP13020,890 stable allocator returns,
no invalid observer diagnostics. At peak reserve free186, startup
free16, combined live1796. Full270-word extent observed after registration.
Existing native profile/startup56 PASS; independent exact replay SHA256
547328e1ed5901e6a904943db62fdf6c8bedecc5930d42a3739029a77b2663fb.
Raw peak improvement53, not221: free storage is not contiguous enough
for the wide argv. Remaining1313 words to12KW,289 to13KW. Actual
assigned VM still14KW. No whole-shell timing, full swap/lifecycle/
other-profile/physical qualification. Retain private experiment,
not accepted production baseline. Do not remove text protection or
change kernel semantics. Before integration establish existing Policy
coverage for post-init reachability and mutable private image swapping.
No new verifier. No install or merge.

Evidence HOME/tmp/dsh-borrow-20261210-v304.S735JG and
HOME/tmp/dsh-startup-reclaim-20261210-v305.xzeSeg. Research scripts,
source snapshots, exact input hashes and measured tables in
daimos-tools/research/p10super-v304/ and p10super-v305/.
