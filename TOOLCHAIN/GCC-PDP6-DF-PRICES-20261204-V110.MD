# PDP-6 GCC static DF arithmetic prices (F8.1, v110)

2026-12-04. F8.1 complete; F8.2 and F8.3 remain open. The arithmetic
runtime implementation was completed and qualified in F5, then selected
at static link time in F6. This change recalibrates optimizer estimates
against the actual standard-built archives, not another runtime variant.

## Matched-call measurements

The existing pdp10-testkit test-gcc-pdp6-df-cost-v42.py now accepts an
explicit --arch base or pdp6 for its sample runs. Its independent archive
inspection and image replay check the matching static member, complete
linked image, physical result words, callee-saved registers and SP.
The sample domain is unchanged: canonical finite operands, zero,
alignment, cancellation, signs, limb boundaries, normalization and
seeded random fractions with in-range expected results. Each call
has a control returning the exact expected words. The timing correction
retains the v42 convention: subtract control ticks and add two core
MOVE prices (8471 each), direct POPJ (10240) and PUSHJ (6670). The complete
AAP V2 opcode histograms reconcile with each model total. These are
nominal matched-control sample estimates, not universal latency bounds.

| Operation | Samples per ABI/implementation | Portable min | Portable max | Native min | Native max |
| --- | ---: | ---: | ---: | ---: | ---: |
| ADD | 56 | 761865 | 1424921 | 279546 | 536374 |
| SUB | 56 | 781066 | 3658662 | 284246 | 1366245 |
| MUL | 56 | 270527 | 3795223 | 217794 | 647784 |
| DIV | 55 | 240725 | 9182342 | 217774 | 798955 |
| NEG | 34 | 85779 | 154148 | 61597 | 117951 |

514/514 exact call/control pairs per implementation, 1028 total pairs,
2056 guest runs. Both integer ABI samples including control and call
model totals match exactly within each implementation. No physical
hardware timing claim. Nominal model SHA256:
33c65aac396d2b00949e34906201e53764a90eca5f1edbf8d2542101bd367593.

## Optimizer selection

Separate generated pdp6-prices-native-v109.h and
pdp6-prices-portable-v109.h contain the sample maxima. Both headers
regenerate byte-identically from their saved sample JSON. The existing
pdp10_pdp6_softdf_ticks_v42 adapter selects the native table only for
the bare target and effective march=166, using TARGET_166_NATIVE and
the existing bare-target guard. Portable base tuned for the 166 uses
the corrected portable table. Non-bare environments retain their
historical v43 estimates. The speed-active guard still excludes size
mode, extended addressing, other CPU profiles and incompatible tuning.
The DF helper guard excludes G-format and hardware DF. Existing
conservative argument/result register copy and guarded memory/constant
load allowances remain. The five supported arithmetic RTL forms are
NEG/PLUS/MINUS/MULT/DIV. This is not a new expansion, a universal
comparison/conversion price or proof that all five hooks are reached
naturally by every optimization pass. F8.2/F8.3 address those boundaries.

## Resident memory and stack checks

Standard-built native arithmetic members total 395 TEXT words versus
903 portable. ADD and SUB share one member and must be counted once.
No runtime DATA/BSS or dispatch added. Fresh matched v87/v89 profiles
reproduce the v94 results exactly for each integer ABI:

| Operation | Portable mean ticks | Native mean ticks | Portable stack words written | Native stack words written |
| --- | ---: | ---: | ---: | ---: |
| ADD | 1616518 | 605693 | 16 | 4 |
| SUB | 1401017 | 513531 | 16 | 4 |
| NEG | 148344 | 108217 | 1 | 1 |
| MUL | 3589137 | 584787 | 38 | 8 |
| DIV | 7839492 | 692694 | 22 | 8 |

Each profile has twelve input calls and a matched control; thirty
profile executions total. Sentinel changes are a lower bound on high
water. The profile vectors differ from the v42 price samples, so their
means need not lie below the v42 sampled maxima. These gains belong to
F5/F6 runtime implementation and selection, not the new cost adapter.
Do not charge the entire helper body at each call site: archive extraction
is a one-time cost. Composed size costs and memory/stack accounting remain
F8.2/F8.3 work.

## Compiler regression and evidence

v105 baseline, v109 initial adapter and final v110: each 24/24 compiled
arithmetic configurations pass 257 exact DF results per cell. All 24
assembly outputs and DXRs match byte-for-byte, aggregate resident
72146 words and AAP model ticks 8897658636 per build. Aggregate words
sum separate linked test programs, not simultaneous RAM occupancy.
KA10/KI10/KL10/KS10, both integer ABIs and four optimization levels,
32/32 v105/v110 assembly comparisons identical. No later-CPU execution
claim and no size/time gain from the new pricing alone.

Private stage HOME/tmp/pdp6-task-f8-v109.gCqOkRJU/prefix-v110.
Final cc1 SHA256:
f8fcea7ff70fbb8eabf65a2b83aa98658acf33ce5c457b74128a2d2bcab29a89.
All four libgcc archives byte-identical to v105. Native and portable
sample evidence HOME/tmp/gcc-pdp6-df-cost-v42.atm_qmej and
HOME/tmp/gcc-pdp6-df-cost-v42.iwiriql3 (df-price-samples-v42.json).
Compiler evidence HOME/tmp/gcc-pdp6-df-cost-v42.ctctn36r (v105),
HOME/tmp/gcc-pdp6-df-cost-v42.76n3e1r0 (v109), and
HOME/tmp/gcc-pdp6-df-cost-v42.lg9w41li (v110).
Stack profiles HOME/tmp/gcc-pdp6-native-profile-v87.fdf56p3f and
HOME/tmp/gcc-pdp6-addneg-profile-v89.p4bb_k7w.
Build, profile, sample and compiler logs in the private stage parent.
Initial native sample fixture retained one portable-only assertion;
corrected before the successful measurements. Test inventory unchanged:
755 scripts, 2700 matrix sources, 609 special entries, zero issues.

F8.1 complete. F8.2 conversion/comparison and call-site size/address
pricing, F8.3 composed costs and source-form inventory, F9 and G open.
No production installation, commits or pushes.
