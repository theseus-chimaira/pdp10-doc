# GCC target-character string builtin folding (v1)

Status: verified and installed, 2026-12-01.

## Representation and repair

The earlier GCC-STRING9-BUILTINS-20261120-V1 repair correctly
decoded target string lengths and literal copy data, but rejected
the two-host-octet 9-bit representation in c_getstr. The generic
host character searches therefore declined the historical folds.

The new builtins.c target reader uses the STRING_CST element
metadata established by the wide-literal repair. It distinguishes
bounded C strings (first complete target NUL) from raw byte data,
preserves all nine bits, and returns offsets in target character
units. Writable literals and wide representations are not treated
as immutable narrow C strings. Constant data proofs reject source
side effects.

Target-character folding covers strstr, strchr/index,
strrchr/rindex, strpbrk, strspn, strcspn, strcmp and strncmp.
Empty and single-character search transformations retain argument
side effects and use the existing library declarations. Empty
strcat and strncat transformations and the full-length strncat
to strcat reduction use the logical source extent. The existing
bounded memory-copy reader and ordinary runtime fallbacks remain.
No new target runtime helpers or library modifications.

## Verification

Eight unchanged historical string-opt sources: 264/264 formerly
failing optimized cells pass; all 352 admitted cells pass, including
88 previously passing cells. Three new GCC-only testkit regressions:
- gcc-string9-search-fold-v1.c: 11/44 -> 44/44, 40 checks including
  high bits, negative character arguments, embedded NULs, offsets,
  search direction, spans and unsigned comparisons. Optimized
  fallback definitions abort, requiring actual folds.
- gcc-string9-side-effects-v1.c: 44/44 -> 44/44, 27 checks of
  unknown pointers, side-effecting arguments and append results.
- gcc-string9-writable-literal-v1.c: 11/44 -> 44/44, 13 checks
  under -fwritable-strings with mutation through an escaped pointer.

All 484 installed acceptance cells match staged assembly.
7090 accumulated guard cells recompiled using 3995 distinct
original commands: 6749 assembly-identical (6425 previous pass,
324 compile_only), 341 changed cells replayed (264 B10 recoveries,
77 previous pass). No regressions. Unchanged assembly retains
previous execution evidence; not a new simulator execution.
The guard manifest excludes 352 overlapping acceptance cells.

## Footprint

Changed historical-source image deltas, target words:
string-opt-1 -62..-52; string-opt-2 +256..+287;
string-opt-3 -53..-48; string-opt-4 -49..-44;
string-opt-8 -52..-51; string-opt-9 -41..-3;
string-opt-10 -5..+246; string-opt-11 -107..-80;
string-opt-12 -77..-55.

Guard BSS unchanged in 264 cells; +1 word in 77 cells (44
string-opt-2 and 33 string-opt-10) because the newly linked existing
kcc-libc-string-v1.s archive fragment includes the strtok cursor.
Its other bundled string functions explain the larger images.
The writable-literal test also gains one BSS word in its 33
optimized cells and up to 492 image words, reflecting required
runtime calls rather than invalid constant folding.
Search and side-effect tests shrink by up to 260 and 95 words,
respectively. Smaller archive-member granularity is a possible
separate RAM optimization; no library restructuring here.
Peak stack and execution speed not measured.

## Queue

B10 closed, 264 historical cells recovered. A fresh replay of
the remaining queue identified all 33 B12 cells as already repaired
by the earlier addressable partial-store correction. See the
retrospective verification in
GCC-ADDRESSABLE-PARTIAL-STORE-20261130-V1.MD.
Only 8 B11 stdio builtin failures remain; all reproduce on the
installed compiler. 2272/2280 original historical cells resolved.
No full-matrix sweep, extended-section verification, alternate
string byte-size sweep, KCC replay, or DAIMOS modification.

Installed cc1 SHA256:
f6c6e45aa6c4dfb4bed45649b812626b2dafaba45d6bcb70e186f454d2753513.
Previous cc1 SHA256:
d7e5942ad7c807ab39254f40d659bb95a3e98c79885766f32bef0bfdb93f0fa5.
Previous compiler backed up.

Evidence: $HOME/tmp/gcc-string-builtins-v1.OOREQSPR/.
Testkit manifests:
- PDP10-GCC-STRING-BUILTINS-REPLAY-20261201-v1.tsv
- PDP10-GCC-STRING-BUILTINS-GUARDS-20261201-v1.tsv
- PDP10-GCC-NESTED-LIVE-FIELDS-REPLAY-20261201-v1.tsv
- PDP10-GCC-RUNTIME-CLASSIFIED-20261201-v24.tsv (B10 closure)
- PDP10-GCC-RUNTIME-CLASSIFIED-20261201-v25.tsv (B12 closure)
