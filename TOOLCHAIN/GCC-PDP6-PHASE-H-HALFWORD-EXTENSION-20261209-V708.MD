# PDP-6 GCC Phase H: halfword extension V708

2026-12-09. KCC-guided indirect-record-index review. Ordinary GCC record
pointers can retain a subword selector; do not assume the word origin
from record stride alone. Instead use the architectural HRRE to extend
the low 18 bits of a full register. V691 changes sign_extendsi for
Type 166 optimized modes from LSH/ASH or TRNE/ORCMI to HRRE. Exact
length attribute: one word. V692 uses GCC 3.2 symbol_ref syntax, after
an initial rejected match_test attribute expression. No O0 change.

V691: 940 exact, 84 changed, 48 faster and 36 slower. The Packed
named/union-width cases sign-extend a halfword immediately before zero
extension of the same AC. V695 peephole2 removes the redundant sign
extension in O2/Os but is not enabled at O1. V696 puts the proven
same-AC adjacent overwrite case in the existing final extension-elision
pass, not a new global policy. Do not cross label, jump, call, asm,
frame-related successor or intervening instruction. Keep the second
extension for the existing backward zero-extension proof. V697 updates
UNSPEC_SIGN_EXTEND 18 price to the existing PDP6_HALF_LOAD_AC; all 1024
objects exact to V696. No new cost calibration claim.

| Fixture, PDP6 ABI71 O1 | V688 words | V697 words | Time change |
| --- | ---: | ---: | ---: |
| dynamic-scalar-member-v1 | 925 | 923 | -1.0593% |
| indirect-record-index-v1 | 802 | 800 | -1.3510% |
| frame-slots-v176a | 1400 | 1398 | -0.6138% |
| packed-named-v187 | 931 | 922 | -0.9271% |
| packed-union-width-v192 | 925 | 919 | -0.8693% |
| scalar-domain-v172 | 2297 | 2293 | -0.6421% |
| packed-union-identifier-v1 | 648 | 646 | +0.0241% |

V697 complete H: 940 exact, 84 reused exact independently qualified
outcomes, 72 smaller/faster, 12 smaller/slower; -324 resident words
summed over repeated profiles, no resident or stack regression.
The twelve slower cases are the four profiles of packed-union-identifier
at O1/O2/Os. Old positive-value TRNE skip sometimes faster than HRRE;
+202/+242/+142 modeled ticks respectively, -2 words each. RAM-first
trade-off explicitly retained as an open optimization, not a tolerance.
H rank unchanged: O1 256/0/0, O2 92/12/152, Os 194/32/30.
32 ties and 50 small wins open. 80/80 KCC candidate O1 comparisons
still faster under GCC; KCC smaller 16 and lower stack 19. KCC unchanged.

V698 extra G: 446 exact assembly, 12 object identical, four changed
packed-convert-v27 lowering objects. V701 attempted wrong crt startup
and failed duplicate __test_exit link, not compiler failure. V703 uses
crt0.s for its self-defined exit symbol; all four independent links
and eight dual-emulator guest runs pass. V702 original extension-elision
proof, 1344 checks across all opt modes. V704 224 new length/context
checks using V284 detached RTL approach, including different AC, width,
labels, barriers, asm, frame markers, intervening/deleted instruction
and O0 controls. All pass, live seed code unchanged. Bounded proof only.
V694 earlier speculative build not promoted. V700 clean production
runtime files byte-identical; 11 generated files exact to candidate,
three intentionally changed vs earlier generation (insn-attrtab,
insn-extract, insn-output). V705 1024 H and V706 462 extra G exact.
V707 promotes only cc1 with V688 backup, 16 exact postinstall objects
and freestanding selector PASS. Original host tools retained.
Commit 1a5f5ad1f5cc55d4b620ce12447999fccffc5853, not pushed.

Next examine a provably dead sign extension before an equality test
with nonnegative representable constant, using sound liveness and
zero-extension proof; do not rely on stale death notes at final output.
Continue direct halfword access only with valid origin proof, and
packed-record-byte-position and ac0-crossword inventory. H open.
No non-PDP6 CPU qualification in this round.

Manifest PDP6-GCC-PHASE-H-HALFWORD-EXTENSION-20261209-V708.json
SHA256 c61a8ac235add426c76a2ce69ee993c98dc8b111e2571dabbead935e9dad7e99.
