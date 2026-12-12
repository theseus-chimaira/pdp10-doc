# PDP-6 GCC Phase H: symbolic selector V1639

V1622 isolates the complete first-slot symbolic native9 pointer
construction in one pure RTL UNSPEC with an earlyclobber scratch.
The quotient and remainder do not remain separately live across
calls. Both index ACs exclude AC0. The emitted five/six instructions
mask the remainder, arithmetic-shift the index, MOVEI the relocated
word coordinate and HLL the final selector from four immutable words
per referencing unit. Exact canonical P/S/I/X proof is mandatory.
V1622 H1024 both modes PASS,32 O2 changes,-424 words/-256021216
ticks/0 stack; O2 actual144,Os actual2 due to smaller O2. V1631
allows the same operation at Os,32 additional changes,-116 words/
-29214144 ticks/0 stack. V1627 and V1635 each32 guest PASS,2112
relocated pointer arithmetic checks without synthetic dereference.
No new ordered physical transaction measurement (table reads added).
V1629 G462 both DAS objects exact,130 debug-comment changes;
V1631 exact G assembly to V1622. First audit V1628 started before
the G corpus was complete; V1629 completed successfully.

V1631 H1024 both modes PASS,64 changed vs V1609,-540 words/
-285235360 ticks/0 stack,zero absolute loss. Os0/256 actual
(28 ties),O2 156/256 (12 ties),O1 zero,KCC0/814. O2 nofold
gap4423285046 vs4580742534; relative count rises from V1622
because Os improves. Cumulative -2206 words/-492494752 nofold
or -492502952 legacy ticks/-4 stack vs installed V1454.
Private candidate; clean release/promotion open.

Manifest PDP6-GCC-PHASE-H-SYMBOLIC-SELECTOR-20261211-V1639.json
SHA256 f5a6fd71410ff34d0821571c973a1ae6608309808576dc84b8527329fee0c771.
