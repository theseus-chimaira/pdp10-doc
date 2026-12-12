# GCC PDP-6 Phase H: two-word save frames V2011

## Selection policy

V2005 shares the pure-save selection between prologue and epilogue.
For local Type 166 O2 frames saving two callee-saved words, with
single-word MOVE and no local, outgoing, pretend-argument or static
chain storage, use two PUSH/POP pairs instead of fixed-slot moves and
the two explicit stack adjustments. One-word, Os, larger fixed-slot
and BLT frame policies otherwise remain unchanged. V2003 two-word
probe passes O2/256, saving114 words and18,247,772 model ticks. Extending
the rule to three saved words gives two DI timing regressions and is
rejected despite greater aggregate savings; nominal prices are not
an exhaustive data-dependent timing guarantee.

The two-word policy alone creates two one-word Os rank deficits.
V2004 bypasses the four-byte store and repeated typed byte adjustment
only for an already proved short_crossword access using native IBP.
Reuse the existing physical common-final-word-store lowering. Other
origins and volatile policy are unchanged. Os256 passes,8 objects
changed,-20 words/-3,593,356 ticks/0 stack. V2005 combines both rules
and closes the size rank again.

## Qualification

H1024 per DAS mode PASS (V2006/V2007),46 changed objects (38 O2,8 Os).
Relative to V2002: nofold -134 resident words/-21,841,128 model ticks/0
stack; legacy -134/-21,867,112/0. No absolute regressions. O1 zero,
Os0/256 (35 ties),O2 rank133/256 (16 ties), both modes.

G434 assembly exact,28 changed residual/lowering/floating cells replayed
on both DAS modes using existing V169/V588 oracles and qualified V1095
SIMH. V2010:112 control/candidate profiles PASS; each mode -84 words,
-15,006,651 ticks,0 stack. Independent V132 frame oracle requalified as
V2009:20 configurations and40 guest checks PASS, including true SP and
saved-register sentinel checks. The changed expected O2 frame shape
admits two saved words, not three. V373 regression passes all eight
corrected cases and reproduces all eight expected control failures.
V202/V203 transaction objects are identical to V2002; previous physical
observation is retained by exact identity, not a fresh observation.

Private V2005 candidate; installed V375 unchanged. Independent KCC,
broader physical observations, O2 rank closure and consolidated release
remain open. Absolute gates unchanged.

Manifest PDP6-GCC-PHASE-H-O2-TWO-SAVE-FRAME-20261212-V2011.json
SHA256 d21513d59253511ef79ea846b6a5f2a42bcf60ff0db4bf982e6bf6f2500131f3.
