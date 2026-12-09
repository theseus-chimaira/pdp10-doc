# PDP-6 GCC Phase G clean candidate and incremental delta v354/v355

2026-12-08. Clean isolated HEAD 6a0dc378 with the exact v353 pointer
optimization. The first build lacked intentionally untracked generated
configure scripts; the second failed with the default modern host
C dialect. The third uses canonical regenerated configure files and
existing build.sh host flags. Full all-gcc succeeds without modifying
host or target source to suppress those failures. Stage only cc1 in
the private prefix. No installed files changed.

All eleven generated pattern files match v322 exactly, as do the
four newly built libgcc archives (220 members). All fourteen rebuilt
runtime archives are byte-identical to the private v353 experiment.
The 924 natural C assemblies from the clean compiler and v353 match
exactly. Compare each current root with v348. Preserve 304 exact
root/image/map/model results (608 outcomes). Independently link and
execute the remaining 620 images on both models (1240 PASS). The
classified pattern definitions remain unchanged.

Aggregate resident words decrease from 3466813 to 3447743, AAP steps
from 194506488 to 193185829. Four O2 stack-pointer-insert cells grow by
two words and eight steps each; the source pointer is a literal and
changed allocation produces one extra register move in each of two
functions. 28 individual cells have increased step counts, including
those four. Record these as cost tradeoffs, not semantic failures.
These aggregate counts are not a single program's footprint or
elapsed time. The eight optional heap/stdio archives retain v353's
196-word aggregate reduction relative to corrected v322.

All 96 historical packed/SC request images changed and were replayed
with the original independent address-relative oracles and exact
observer binaries. All 1536 marked intervals and 4464 ordered target
requests pass; 96 injected extra-read controls reject. Ordinary guest
outcomes are already included in v354, not new ordinary runs here.

At consolidation verify 9528 artifact checks, including root source,
both assemblies, two assembler objects, trace, model image/map/logs,
and request artifacts. Extract 59 previously unjoined normalized
form keys from actual linked code: 578 distinct exact words in 6039
occurrences. Preserve classification; these are delta timing/context
obligations, not newly defined machine patterns. Some forms use a
previously unobserved emitted opcode in the natural corpus (HLLM),
whose generic halfword semantics already exist. Full affected context,
price, deployment and acceptance remain open. No source merge or
installation yet. 1398 testkit scripts, zero ownership issues.

Manifest PDP6-GCC-PHASE-G-CLEAN-DELTA-20261208-V355.json.
SHA256 f6bf5922340d892625e555ca6cec2b533ff3897409fd1c834c50682305149d1f.
Evidence HOME/tmp/gcc-phase-g-clean-v354-r3.jcIErC48;
HOME/tmp/gcc-phase-g-request-delta-v355.NhdXhkiG.
