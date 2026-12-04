# PDP-6 Task D: shared libc benchmarking and optimization v58

Task D CLOSED after the focused qualification below. Canonical source
owner KCC 613877b; testkit ee1a1fd0 and b5461985;
GCC task status e1ed3a3c. No compiler implementation change,
no native KCC self-host rerun and no full GCC/KCC compiler sweep.
Production installation is unchanged. Current combined candidate is
HOME/tmp/pdp6-task-d-v58.IcyjCe3U/prefix-v58.

## Scope and selection policy

Benchmark the ten hot assembly routines of the common freestanding
core: memcpy, memset, memmove, memcmp, strlen, strcmp, strncmp, strstr,
strpbrk and strspn. The eight less-frequent C string functions remain
in the existing common member. Other raw-byte operations (p10bytes-v2)
and BLT crossover are Task E scope; compiler conversions, math, heap,
formatters and all remaining emitted form classes are Task G scope.
Optimize resident words first, modeled speed second; retain fast aligned
word paths rather than force all transfers to byte-only loops.

All optimized routines preserve the existing ordinary local 9-bit C
pointer ABI, return values, unsigned comparison, overlap handling,
call-clobbered register usage and independent archive extraction. No
new stack, writable library data, helper dependencies or new public
symbols. Noncanonical global/extended or wrapping pointer ranges are
not the supported domain of these local-pointer routines. The memcmp
full-left-half comparison preserves the original P/S/I/X check for the
word path; unequal halves take the byte loop. All four routines remain
compatible with the existing native/raw integer ABIs. The threshold
remains four complete words for BLT; Task E will measure it separately.

## Changes and measurements

| Routine | Old member words | New member words | Old ticks | New ticks | Cases |
| --- | ---: | ---: | ---: | ---: | ---: |
| memcpy | 51 | 46 | 93612091 | 92503381 | 160 |
| memset | 46 | 40 | 10641512 | 9948918 | 40 |
| memmove | 79 | 67 | 60444793 | 52109092 | 96 |
| memcmp | 42 | 36 | 334530900 | 248132727 | 448 |
| Total | 218 | 189 | 499229296 | 402694118 | 744 |

29 resident words saved (13.3%) when all four members link. The total
native archive member extent is 887 -> 858 words, not the resident size
of every program. A memmove-only caller extracts memcpy as well; the
combined dependency shrinks 130 -> 113 words. Aggregate logical ticks
fall 19.3% over this fixed scenario mix, including identical caller
and return overhead. Not a general workload speed guarantee. All 160
memcpy and 40 memset cases improve. Memmove has 77 faster and 17 slower
cases (two equal); memcmp has 333 faster and 99 slower (16 equal). See
per-case evidence; individual short cases can lose to dispatch cost.
The permanent aggregate manifest is
pdp10-testkit/manifests/PDP6-LIBC-BENCHMARK-20261204-V58.tsv.

- memcpy: keep count in AC3, share byte tail, remove redundant register
  copy and invert the peel test to avoid TRNA.
- memset: build replicated word only on the word path, keep AC2's
  original fill, share tail and simplify peel check.
- memmove: combine endpoint remainder loops, defer copies until reverse
  path, and reverse canonical P by adding nine. When P becomes 36,
  reset it to zero and move to the preceding word. Existing forward
  memcpy and backward complete-word path remain.
- memcmp: one-time alignment classification, fixed local loop target in
  AC7, keep pointers canonical while advancing complete equal words,
  compact normalized mismatch result. The indexed SOJN has only two
  local loop targets, both set within the member. Preserve equal-offset
  peeling rather than sacrifice the unaligned-but-compatible word path.

The byte-only assembly references occupy 8/7/39/18 words for
memcpy/memset/memmove/memcmp respectively (memmove additionally needs
8-word memcpy). They use 104862256/17110523/73851802/266767584 ticks.
Although smaller, they discard large aligned word transfer advantages;
all four final candidates improve aggregate ticks versus the scalar
reference. The initially smaller memcmp hybrid without equal-nonzero
alignment peeling was rejected after measuring the regression on long
same-alignment comparisons. The final dispatch preserves that path.

| Routine | Assembly words | GCC -Os words | KCC opt words | Assembly ticks | GCC ticks | KCC ticks |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| strlen | 7 | 10 | 15 | 16884501 | 16827759 | 27807661 |
| strcmp | 12 | 12 | 26 | 7959770 | 8188621 | 14312996 |
| strncmp | 14 | 19 | 32 | 7883153 | 9428110 | 15924925 |
| strpbrk | 13 | 17 | 30 | 22767234 | 25361509 | 43441302 |
| strspn | 14 | 19 | 32 | 25318825 | 34160040 | 54336905 |
| strstr | 28 | 29 | 41 | 25144662 | 41807850 | 73959139 |

48 cases per string routine; all six existing assembly implementations
retained. GCC strlen's minor aggregate speed benefit costs three words.

## Qualification

- Permanent benchmark-pdp6-libc-v58.py: 1032 scenarios, 3096 real AAP
  executions of actual DARC members, final candidate/old native/scalar
  for memory; assembly/GCC/KCC scalar for strings. Host checks initial
  linked data, exact return value, every source/destination physical
  word and guards, HALT and reconciled interval counts/ticks.
- Final 744 memory and 288 string scenarios include offsets, zero and
  partial lengths, four-word crossover vicinity, long aligned/unaligned
  transfers, overlapping forward/backward/self and disjoint memmove,
  first/last mismatch, high-bit bytes, search hits/misses/empty patterns.
- Permanent test-pdp6-libc-memory-v58.py: 12/12 compiled C configurations
  on AAP/SIMH. GCC O2/Os native71/raw72 and KCC opt/noopt. Each executes
  144 length/alignment combinations, both comparison signs, upper-bit
  fill, overlap and guard checks. Exact selected archive paths and
  paired linked images checked. Repeated after final memcmp guard.
- Common core build, split/all equivalence, two compiler-view install,
  hardlink preservation, ABI isolation, missing-member rejection PASS.
- Installed selective archive extraction and GCC/KCC callable ABI PASS
  on the first compact version; final full archive tests above pass.
- Five final compiled multilib selection probes PASS. All common raw
  member objects equal native counterparts; native/raw export sets
  unchanged. Exactly four native archive members differ from production.
  The native/raw libgcc archives are unchanged.
- Reference C files reformatted after the benchmark; all 12 assembled
  GCC/KCC reference objects reproduced exactly. Script ownership 729,
  zero issues.

Initial benchmark harness corrections: assembler data directives use
explicit leading-zero octal constants; adjacent labels require separate
lines; a scalar memmove reference initially lacked the endpoint label.
The private raw archive selection initially resolved the libgcc symlink
back to production, selecting its old raw libc sibling. Copy both
unchanged libgcc archives into the private compiler directory to keep
its actual sibling selections consistent. None of these corrections
changed production. Initial experiments and final benchmark retained.

Final native archive SHA256:
372adc4e00d2c475da9be5d8eac638c4360b1eadf80776f4263443a8ed302bbb
Final raw72 archive SHA256:
4eead0084dd1ad980f496ec6db92d5dbe594ea9957bdd458594f13ef6e173b4b
Production native archive remains:
c45afd2b2d1c14a4d1dc16089a777a8ff79c08c72e11d727277421d4fe2ebfef

Evidence HOME/tmp/pdp6-task-d-v58.IcyjCe3U: stage-final-v58,
raw-final-v58, prefix-v58, original/candidate/scalar/hybrid/dispatch
experiments, permanent-final-v58.log, c-callers-final-v58.log,
common-install-final-v58.log and multilib-guard-v58.log.
Final benchmark HOME/tmp/pdp6-libc-benchmark-v58.2ouvt_z2/results-v58.tsv
SHA256 d819dc5c7c062581169bd9e3378f8a8c9c74994f407b780aadce8e0e336ee8cf.
Final compiled fixture HOME/tmp/pdp6-libc-memory-v58.3oj5rfyl.
V10 source ledger binds 76 identities (ten additional common routines).
Bounded audit PASS: 1324/1324 ordinary forms, 32 special formulas,
928 exact historical link reconstructions and 4493020 priced intervals.
The retained v46 corpus remains historical evidence, not a new sweep.
Task G source-complete supported-domain coverage is still open.
V10 review SHA256:
27ba9d2a43f1dcd1ab833738a5ca13ece3006c474ea9d4260ccee3d11e35619b
Audit SHA256:
74d048bcbbe90637f8c03928cb9f6e74b70a4d062ac4f495371f2e00e934d51a

Next Task E: BLT threshold selection with direct and compiled comparisons.
