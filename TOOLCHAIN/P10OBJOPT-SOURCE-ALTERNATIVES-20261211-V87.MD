# P10OBJOPT source alternatives V87

2026-12-11. Continue V86 primary corpus, DSH main target, fixed KCORE
mature reference; MRES secondary. No size-only fixed KCORE campaign.
Experimental Python source-preparation driver reuses V291 candidate
report, V292/V295 assembler marker binding and V64/V70 direct
ADDI/SUBI-one/plain-JRST source form. Input explicit source/object
pairs. DAS -F -C with markers must reproduce original DOBJ bytes.
Generate separate candidate source/object, not production edits.
Only direct symbolic JRST on adjacent source lines, one replacement
per candidate. Not a generic DOBJ rewriter or new Policy/verifier;
report admission alone is not equivalence proof. C V80 score chooses
among explicitly supplied alternatives. No KCORE candidate applied.

Three source-bound candidates, each one TEXT word shorter, DATA/BSS
unchanged. DSH actual source dsh_pipe_record tail to dsh_pipe_words,
offset011560 (nearest exported name misleading), ADDI3,1/JRST -> AOJA.
Before11251->11250, folding41->39, after11210->11211, reject.
First test incorrectly expected local saving to imply global saving;
corrected expectation to compare actual global score, not force
candidate. Selected DSH10277/BSS933 DXR and map byte-identical V73,
DXRCHECK and existing startup adjacency check PASS. No new guest
run required to establish byte identity; no new runtime qualification.
Libgcc PDP6 native71 and raw72 __adddf3 offset075 generated variants
byte-identical to prior qualified V64 candidates; retain32 fold words,
resident1950->1949 and1781->1780 in full multilib object sets. No new
native fixture execution or archive install. Six joint score rows.
V291 pair regression PASS; added testkit driver reuses V291 fixture,
only one supported direct positive emitted, no rejected sites emitted.
No automatic transformation of all reported candidates, no new C
subcommand, arbitrary assembly parsing or flag-liveness proof.
Research directory p10super-p10fold-20261211-v87, source/score drivers,
plans, exact binding artifacts, input hashes, cumulative SQLite.
V86 hashes verified. No production changes or Policy change.
