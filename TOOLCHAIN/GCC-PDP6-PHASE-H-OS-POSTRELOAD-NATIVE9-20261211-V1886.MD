# PDP-6 GCC Phase H: Os postreload native9 V1886

V1879 retains V1854 supplemental PRE. The V1870 peephole operates
after register allocation, only on the existing untied six-word
symbolic native9 sequence at Os. Both hard ACs must be nonzero and
distinct; the index must not be fixed and existing peep2 liveness
must prove it dead after the insn. Reuse the existing five-word
V1744 destructive pattern without new pseudos or allocation changes.

Early destructive emission loses PRE gains (+122 words in the
27-cell probe). Late preallocation splitting passes Os256 but
introduces ten absolute time/stack regressions. Additional matching
scratch constraints are ineffective, including reversed priority.
Postreload selection avoids these allocation regressions.

V1871/V1872 identified a reproducibility defect: the V1800 source
directory did not include the separate manifest-bound local-alloc.c
V1811, loop.c V1813 and reload1.c V1828 snapshots. A control rebuild
without the peephole reproduced the first ten unexpected O2 deltas.
Restoring the three exact files gave 12/12 affected O2 assemblies
identical to V1854. V1879 is rebuilt on that complete source state.

V1880/V1881 H1024 both DAS modes PASS; 60 changed Os objects,
all other optimization levels object-identical. All Os objects
exact to the prior V1870 results, enabling hash-bound reuse.
Delta against V1854 (resident words/model ticks/peak stack):
nofold -268/-69740168/0, legacy -268/-69770208/0. No absolute
losses. G462 exact objects in both modes; 454 assembly exact,
eight BLT comments differ only in MD source line numbers.

V1883 symbolic controls32 PASS,132 raw pointer cases/run,
four destructive sequences reached in each candidate Os profile.
V1884 existing V202/V203 physical observer16 PASS,256 intervals,
792 requests, accessor bodies rebound to exact H assembly.
The physical scope is the marked fixture intervals, not a proof
of all accesses or selector table reads.

Os rank15 -> 11/256 deficits (29 ties), excess119 nofold/117
legacy words. O2 rank147 -> 148/256 (12 ties) solely due to the
faster Os result. O1 zero deficits. No independent KCC rerun.
Cumulative resident savings696 words vs V1828. Absolute gates
unchanged. Private candidate; consolidated clean release and
production promotion remain open, V1454 unchanged.

Manifest PDP6-GCC-PHASE-H-OS-POSTRELOAD-NATIVE9-20261211-V1886.json
SHA256 bc30fa0752345a375994779ca1b0730d95d43e5c39f31c85a884b01ed84de80f.
