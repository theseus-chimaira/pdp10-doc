# Conditional suffix selection V48

2026-12-11. Experimental host research. No production modification.

Enumerate all subsets of the V47 baseline-compatible candidate pairs.
Reject overlap between changed branch/donor ranges and any other changed
range or retained anchor. Anchor/anchor overlap is harmless here. This
is an exact maximum over the reported candidates and these interval
constraints only, not a proof of semantic admission. Historical KCORE
4 words; system-boot19 words (previous distinct-donor sum21). Two
fs_backing candidates are mutually exclusive. No new Policy verifier.

Five historical system-boot reference objects reassemble byte-identically.
Three further source-bound experiments, all counts decimal 36-bit words:
file_runtime TEXT1282->1278 (two donor ranges, readchar error and
DUP2 cursor promotion); fs_backing TEXT92->90 (root-write completion
reuses direct root-write completion); proc_swap_mres_v481 TEXT1528->1523
(includes V46 preflight three words plus new transfer-success two).
VFS V46 TEXT1130->1125 unchanged. Combined original vs experimental
TEXT4032->4016, 16 words, 8 additional vs V46. DATA/BSS unchanged.
The six transformed donor sites are source-reviewed, not automatically
admitted by the scanner. Remaining fs_mres one word and scheduler two
words not applied; scheduler investigation V344 remains separate.
No linked image or whole-RAM measurement, no timing claim.

Existing swap transfer V800 and backing dispatch DRM V1 fixtures pass
on PDP-6/KA10, reference/candidate, eight runs. Focused source-slice
FILE tests exercise DUP2 promotion success/refusal/missing descriptor,
READCHAR positive/EOF/error and stack restoration; root-backing test
patches actual root callback and checks write/error counters and return
values. Eight more native runs PASS. Stubbed leaf calls; not a full
kernel acceptance or independent coverage of every possible edge.

Research daimos-tools/research/p10super-p10fold-20261211-v48/:
exact small selector, patches, data/source hashes, native logs and
versioned SQLite snapshot dsh-functions-super-fold-v48.sqlite3,
integrity ok. Focused tests in daimos-testkit/tests/experiments/
daimos-p10super-suffix-20261211-v48.sh, -file.s and -backing.s.
Automatic source transformation, source/Policy closure and integrated
link/boot qualification remain open. No installation or merge.
