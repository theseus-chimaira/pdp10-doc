# GCC v61b: dynamic record-member addresses

## Repair

The local byte-pointer ADDR_EXPR helper returned prematurely for
symbolic member bases and converted narrow record pointers. Both paths
now apply the runtime index at the common adjustment point. A separate
result pseudo avoids overlap with the pointer and index operands.

The expanded regression also exposed a KS10-specific error: for a
halfword starting at bit 9 (POINT 18,word,26), the architectural ADJBP
operation treats the noncanonical selector as one byte per word. A
three-word record stride expressed as six halfword increments therefore
advanced six words. In the independent raw-pointer diagnostic at i=1,
the observed pointer was 112200002607 rather than 112200002604 (octal).
For word-aligned record strides the compiler now scales the index by
physical words and adds to the local pointer, preserving P/S within the
valid local object address range. Other byte strides retain the existing
typed adjustment path. Extended lowering was not changed.

Only gcc/config/pdp10/pdp10.c changes (+31/-4). No new target helper,
static storage, ABI change, or DAIMOS modification. No whole-system
RAM or execution-time measurement was performed.

## Verification

- Compiler ed729884; testkit 1c32a5e0.
- Historical pdp10-byte-pointer-torture-v1.c: 0/16 -> 16/16.
- gcc-dynamic-member-address-v61b.c: 0/44 -> 44/44, with static,
  automatic, narrow, packed and indirect bases, char/halfword members,
  independently relocated record-stride addresses and index side effects.
- Initial candidate passed the torture and first oracle, but failed four
  KS10 cells of the expanded stride oracle. It was never installed.
- Final focused and installed replay each pass 60/60.
- 2,664 exact guard identities: 2,104 -> 2,120 PASS, 396 compile-only
  unchanged, 164 -> 148 runtime failures. Only the 16 torture cells change.
  Baseline taken from accepted v61a guard and additional 396-cell replay.
- Extended runtime and a complete new matrix sweep remain unverified.

## Installation and evidence

Root: $HOME/tmp/gcc-smallest-first-v60g.0NFRhx4h.
Final stage prefix-record-byte-stride-v61b; focused
record-byte-final-focused-v61b; baseline narrow-index-guards-reg-v61a
and record-byte-extra-before-v61b; final record-byte-final-guards-v61b;
installed record-byte-installed-v61b. Independent raw-pointer evidence
record-byte-probe-v61b/record-stride-raw-v61b-run. Archive
install-v61b/local.tar.gz extracted into PDP10_PREFIX; cc1 verified by cmp.

SHA256:
- local.tar.gz: 09054d72a2ef7664b60ca0a9da004535f3213ac6e24fe9c821e55fe2327872d6
- cc1: fff5379786cb4c4af1860dd0042e4d5571e14cc799f6cff5de30e06bab308f0b
- unchanged libgcc.a: 146472ccdf554efbce5df07aad61cc5f9c6d76c4c51eeaf8197b3020afcf3a77

## Historical closure

Audit historical-closure-v61b-audit-v1.tsv: 532 historical runtime cells
pass, 8 compilation failures closed, 8 policy cells retired as
inapplicable. Remaining 2,415 runtime (433 confirmed, 1,982 unreplayed),
236 compile, 65 link, 17 policy, 1 timeout, total 2,734. The additional
strct-pack-1.c cell is verified already passing, not attributed to v61b.
Next exact replay (replay-next-before-v61c, 65 cells) confirms 16 failures
each in pdp10-original-wide-karatsuba-v1.c,
pdp10-packed-unaligned-complex-v1.c, 20010518-2.c and 20020412-1.c.
