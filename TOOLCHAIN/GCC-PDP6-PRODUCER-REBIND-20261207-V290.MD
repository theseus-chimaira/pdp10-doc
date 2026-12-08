# PDP-6 GCC historical producer and scalar observer rebind v290

Complete the historical observer grid on the unchanged private v287
compiler. All 844 remaining cells reproduce their exact v261 assembly,
including 320 scalar observer cells. Together with the 80 changed
objects and 56 scalar cells from v289, the domain is 924 producer
translations and 376 scalar observers, all complete.

The unchanged cells have 12644 derived observations, 168 scalar
observations, zero early split events and 297405 late move observations.
Compare each cell's exact counter population, not just totals.
The five earlier direct site mappings plus three v287 memory extraction
wrapper mappings are source checked. The latter preserve the original
output_bitfield_move argument list, with an explicit emit guard and
separate length query. Current recognizer regeneration and old/current
source hashes checked. Seven scalar condition sites retain their exact
call text. All unchanged derived counters match after these eight
specific site mappings; scalar, early split and late counters match
without normalization. No new guest runs required for this observer
rebind; v288 execution evidence remains bound.

The 36 changed late-alternative cells are reconciled against actual
annotated instructions, using the zero-based printer alternative and
one-based -dp suffix. Retire 56 SETZM (alt 8) and 24 MOVEM (alt 10);
add 56 MOVEI zero (alt 1) and 80 HRRM halfword stores to the same
destination-address populations per cell. This is the v267 correction
of the unsafe whole-word store shortcut. It is an observed form
replacement, not a general equivalence proof. All 80 changed images
have the v288 dual-model execution evidence.

Full current observer totals: 13628 derived, 1404 scalar, zero early
split, 317183 late move observations. Final audit initially read the
report while it was being written; retry on completed report passes.
No trace failures or compiler change. Register two manual audits;
36 pre-existing script ownership issues remain.

Historical observer rebind complete within this finite grid, not
source_complete or G2/G5 closure. Remaining dependency-scoped
static/dynamic form, ordered access, cost/timing and runtime/FP
reconciliation, then original outstanding G2/G5 contexts and G6/G7.
No installation or commit; v261 last integrated.

Private work HOME/tmp/gcc-pdp6-producer-rebind-v290.bzcD4dFv.
Manifest PDP6-GCC-PRODUCER-REBIND-20261207-V290.json.
SHA256 098a7b81e753c1fc69a7c29d7339e7b870339c7f9e7a93d8c448a1b4cdaf4dd0.
