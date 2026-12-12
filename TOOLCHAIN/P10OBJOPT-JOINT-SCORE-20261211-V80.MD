# P10OBJOPT joint object-alternative scoring V80

2026-12-11. Continue V79 common C core and exact selector. Refactor
existing admitted zero-cost group collection into one shared function
for fold and score. Existing instruction/relocation admission and
Cold-List Policy unchanged. No new verifier or production install.

    p10objopt score -L best.list -P best.fold alternatives.tsv

Manifest: each nonempty line is one ordered object slot; tab-separated
paths are alternative DOBJ files for that slot. Caller supplies
semantically compatible, individually policy-qualified alternatives.
Paths are interpreted relative to working directory; use distinct
output files, not aliases of inputs. This is not equivalence, ABI or
archive extraction verification. Do not mix mutually dependent object
changes independently. Exact enumeration of supplied alternatives,
maximum one million combinations; V79 exact node limit per selection.
Score TEXT+DATA+BSS minus admitted zero-cost folding words. Tie-break
smaller pre-fold footprint, then first enumeration order. Reuse fixed
and unchanged slots, reload changed slots only, one live combination
plus one best plan. Stream scores. No partial best plan on evaluation
failure; preexisting output files may remain, check exit status.
No automatic alternative generation or JRST admission. Group scan
still repeated per combination. Static resident estimate, not peak RAM,
measured execution cost or universal link-size prediction.

## Results

V67 native71 768/raw72 384 combinations: all1152 size/fold/total
scores identical. Best lists identical to V67. Best scores949/819,
compared with worst locally minimal alternatives951/821. Best links
1857/1728 image, BSS553, byte-identical to V66 exact fixture images.
No separate native execution of identical images in V80.

DSH V73 shared pools fixed; enumerate original and V70 SIXBIT
append alternatives, and pooled getopt with ADDI/JRST restored vs
existing AOJA. Four scores11212/11211/11211/11210, all41 fold words.
Both peepholes selected; DXR10277/BSS933 byte-identical to V73.
No additional size gain, no new DSH guest or VM peak qualification.

V68 DARC28/DLINK112/OBJDUMP14 combinations: all154 score rows and
best object lists reproduced; existing model offset3 preserved in
this corpus. Six best links total DXRCHECK PASS; native tool best
image/BSS2194/557,5355/73,2676/45. V68's earlier full link matrix
is reference evidence; only best variants relinked in V80.

Eight V78 corpora, three legacy/exact/combined modes each:24 exact
stdout/stderr/plan comparisons to V79 PASS. Six malformed manifest/
budget cases and one fixed slot PASS. V79 exact span PDP-6/KA10 2/2
PASS. Strict C99 build. Research-only sources and Makefile in
 daimos-tools/research/p10super-p10fold-20261211-v80/.
Research database dsh-functions-super-fold-v80.sqlite3 integrity ok;
1310 scored combinations, recorded manifests, best lists/plans,
input hashes and logs. V79 recorded input hashes verified. Testkit
 tests/experiments/daimos-p10objopt-score-20261211-v80.py.
No production changes, merge or installed tools changed. Next:
automatic generation of admitted instruction alternatives and
literal-pool integration; profile-constrained JRST still separate.
