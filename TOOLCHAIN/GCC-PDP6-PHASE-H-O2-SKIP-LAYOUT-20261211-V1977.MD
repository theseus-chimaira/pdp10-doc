# PDP-6 GCC Phase H: short Boolean skip-chain layout V1977

V1966 flag diagnostics on the six largest O2 gap families (24 profiles
per variant) show no-force-mem -36 words/-187203804 model ticks/0 stack,
and no-reorder-blocks -24/-3140853442/0, both without absolute losses.
The latter removes 73 percent of the positive gap within these families.
No-expensive has16 absolute losses, no-strength-reduce24, no-rerun-loop-opt20.
The branch-on-count-reg option is not recognized in this compiler; its
combined flag probe is invalid too. These are diagnostics, not a qualified
change of global default options.

V1967 broadly retaining all old fallthrough edges gives116 absolute
losses over O2/256; reject. V1968 CFG dump of the two-word equality
comparison shows the common join moved before the comparison chain,
turning a one-word skip into a skip plus JRST and adding compensation.
V1969 misses a generated header dependency; V1970 corrects that build
but is too broad (three wide-grid time losses). V1971 restricts the
profitability preference to original adjacent, unplaced forward chains
of conditional jumps to a common join, with no other real instructions
in interior tests and a single recognized one-word Boolean register SET
at the end. Normal edges only. Prefer this structure to a guessed hot
edge on local Type166 O2 without measured branch probabilities. Preserve
other reordering and PGO. Existing recognizer and layout machinery reused;
Makefile generated-header dependencies included in the overlay.

V1972/V1973 H1024 both DAS modes PASS,32 changed exclusively O2;
nofold -64/-124225940/0, legacy -64/-124217574/0 resident words/model
ticks/peak stack against V1959. Zero absolute losses. Os0/256 deficits
(35 ties), O1 zero, O2 rank148/256 (12 ties) in both modes. Initial
diagnostic count146 missed suffix-named profiles; final group-based
count148 is authoritative. Os remains object-identical.

V1974 G454 assembly exact,8 changed lowering cells (BLT Crossover and
Unsigned Divisor One). V1975 used the wrong startup for fixtures without
an exit symbol. V1976 reuses upstream CRT and existing V169/V588 oracles:
32 control/candidate profiles,64 normal AAP/SIMH runs plus32 AAP profiles
PASS. Both modes each -16 words/-2970280 ticks/0 peak stack, zero absolute
losses. Existing V202/V203 transaction objects unchanged; independent
physical observation of newly changed H objects not performed.

V1971 private candidate. Next investigate equally probable diamonds:
generic greedy layout exchanges which arm pays JRST despite equal
estimated frequency. Keep all absolute gates and the relative Os rank.
Independent KCC comparison and consolidated clean release remain open;
production V1454 unchanged. Rebuild with exact manifest overlays,
including bb-reorder.c and Makefile.in, on the V1960 source root.

Manifest PDP6-GCC-PHASE-H-O2-SKIP-LAYOUT-20261211-V1977.json
SHA256 d5c1af3420fd78152acd78feb36b54b66ab87f4a0f75d9697c0f94d3e194e409.
