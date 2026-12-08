# GCC PDP-6 wide arithmetic coverage v318

Continue the original v300 dynamic coverage queue on unchanged
private v301. Codes 154, 162, 163, 178, 183, 227, 237 and 241.
Four base/PDP-6 native71/raw72 profiles, 118 accepted rows and
six correctly rejected same-pair RHS earlyclobber combinations.
Use independent canonical native71 and raw72 representations.

Test tied/disjoint register pairs, direct memory add/sub,
selected immediate addition, register multiplication with
explicit clobber pair, signed scalar quotient/remainder,
native71 immediate and variable logical/left shifts within
0..70, and raw72 sign fill including overlapping source/dest.
Check all non-clobbered ACs, SP and surrounding memory.
65 positive and nine intended negative groups on both models:
148 successful outcomes, 1748 positive checks. Base profiles
are printer controls, PDP-6 profiles supply guest execution.

Two conservative default length overestimates for code241
(overlap); no underestimates. No new wrong-result defect.
Not full alias, memory-count, timing or request qualification.
Eight original obligations gain bounded PASS. Ledger:
72 PASS, four failed/suspect, 45 remaining.

Manifest PDP6-GCC-WIDE-ARITH-20261208-V318.json.
SHA256 f2eab1af9fd230fd944d2ee89969bdc5b2b7482e5f1dd2ff1358a16711a7b6b2.
One manual test registered; 36 existing ownership issues.
No compiler change, installation, commit or KA10 work.
