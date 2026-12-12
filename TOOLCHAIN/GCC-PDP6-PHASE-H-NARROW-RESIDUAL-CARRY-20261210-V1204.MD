# PDP-6 GCC Phase H: narrow residual carry repair V1204

2026-12-10. V1199 normalizes a known start slot by adding it to
signed division remainder rather than the full count (avoiding
signed overflow). The two-sided correction adds branches; only
assembly inspected. V1200 instead retains the established signed
floor quotient and remainder. For optimized local native 6..8-bit
pointers with exact canonical P/S and I/X zero from V613, the
bounded residual IBP sequence crosses at most one word. If Y wraps,
only the low X bit is set. Reuse V1002 repair AND -262145 (TLZ AC,1)
after the sequence; no extra zero-Y carrier. The proven no-carry
path and unknown pointer guard remain unchanged. No cost or ABI
change. Zero remainder skips both the loop and the repair.

H1024 vs V1193:548 exact/464 reused/12 fresh changed PASS; -92 summed
resident words,-1687332 ticks,unchanged stack,zero absolute
regressions. G462 assembly exact. V1202 reuses V142b oracle for
exact emitted at_char7/at_char8/at_uchar6 across16 profiles and both
emulators, 23040 checks, five Y values, two incoming LH values,
24 signed counts incl. MIN/MAX; all bodies match H1024. Synthetic
pointer arithmetic only, not out-of-object C memory accesses.
at_uchar6 PDP6 O1 22->19,O2 23->20,Os21->19. KCC shorter44/814;
Os26/256,O2 156/256 relative losses unchanged. Total -9903 summed
resident words vs V1038. Private candidate, production unchanged;
clean/legacy and remaining release gates open.

Manifest PDP6-GCC-PHASE-H-NARROW-RESIDUAL-CARRY-20261210-V1204.json
SHA256 17fb72d8fd6b26c38e779afaccd30a11d2b7d39669e1a2def5f4bf087d9864f1.
