# PDP-6 GCC signed extraction length v285

The three non-XKL2 extv patterns previously had a constant length of
three words, despite selecting zero, one, two or three words. Share
pdp10_select_extv between the printer and pdp10_extv_length. The static
sequence descriptor binds each template to its word count. The selector
does not mutate recog operands or output statistics; only the printer
does. Preserve the existing right-half scalar precision normalization
from MEM_EXPR, HI alignment hints and the QI fallback. The full-width
same-register form is a zero-word identity, not a history-dependent
elision. No new instructions or cost hook changes.

Fresh bounded validation: 600 recognized cases per compiler, four
base/native PDP-6 ABI71/72 profiles, all three patterns, tied and
disjoint registers, memory forms and volatility; all output sequences
identical before/after, exact length on v285. The first strict probe
used an invalid indexed QI memory form; all 18 such cases per profile
were rejected by v284 recognition. The corrected probe uses a legal
register-held QI byte pointer and preserves the rejected-run logs.
Natural replay: all 68 v279 configurations, 136 fresh AAP/SIMH
outcomes, 68 exact DOBJ comparisons, text total unchanged 53505 words.
The 24 trace cells have 12492 calls, 20 residual overestimates, zero
underestimates, zero late extension elisions. The nine extv differences
are gone. Remaining: code 30 (14) and movdi (6).

No source or deployment completion claim; no full producer/cost rebind.
No installation or commit. Two manual testkit tests registered.
Existing script ownership audit has 36 unrelated issues.

Private work: HOME/tmp/gcc-pdp6-extv-length-v285.EZbgR0mA.
Manifest: PDP6-GCC-EXTV-LENGTH-20261207-V285.json.
SHA256 156679ba075359bdeabb0380998530c3b3d4bb67bb39cfb29e92afd9a2d328da.
