# GCC v61c: static label difference initializers

Parent ed729884; compiler ffc8b360; testkit 9819b49b.

## Repair

The original upstream labels-3.c failed all 44 GCC cells. The C
front end retained the typed pointer subtraction as PDP10_PTR_DIFF_EXPR,
which generic initializer validation did not recognize as a constant.
The target now recognizes same-function label differences, preserving
label liveness through normal LABEL_DECL initializer expansion. Static
initializers retain the word-label subtraction scaled by four C storage
units, with no executable initialization. The GAS byte emitter uses
DAS BYTE fields for these symbolic integer values, keeping adjacent
numeric and symbolic fields in the same word and retaining normal
numeric packing for other initializers. DAS resolves the same-section
label difference; no new assembler or linker feature is required.

Only direct differences and length-preserving or narrowing integral
conversions up to one target word are accepted. Widening a previously
narrowed symbolic value requires signedness-aware relocation semantics;
general arithmetic on symbolic differences and multiword initializers
remain unsupported. An intermediate implementation accepted too much
and produced an ICE for a multiword initializer. The final validation
rejects these unsupported forms with ordinary diagnostics. The rejected
candidate was not installed. No added target runtime routines, writable
static storage, or ABI changes. Arbitrary packed cross-word label
expressions and extended execution were not exhaustively tested.

## Verification

- Original labels-3.c: 0/44 -> 44/44.
- New gcc-static-label-diff-v61c.c: 44 compile_fail -> 44 PASS;
  independent numerical checks of positive and negative differences,
  native byte/halfword/word tables and real computed jumps.
- Registered test-gcc-static-label-diff-v61c.py: 80/80 acceptance and
  diagnostic checks on four native CPUs and four optimization levels;
  accepted cases also assemble with installed DAS.
- Guard replay: 1384 exact identical keys and statuses, 1228 pass,
  36 compile_only, 104 pre-existing run_fail, 16 pre-existing compile_fail.
- Installed compiler focused replay: 88/88 PASS; diagnostic checks pass.
- Full-matrix and extended execution remain outstanding.

The initial patch was adapted from the earlier isolated label-difference
investigation, not merged wholesale. No generated parser changes were
imported. No DAIMOS, DAS, or libgcc source change.

## Installation and evidence

Root: $HOME/tmp/gcc-smallest-first-v60g.0NFRhx4h.
Final stage prefix-label-diff-v61c-v2; label-diff-final-focused-v61c;
label-diff-guards-before-v61c and label-diff-guards-final-v61c;
label-diff-installed-v61c; diagnostics in static-offset-v61c.
Compiler-only install-v61c/local.tar.gz extracted into PDP10_PREFIX;
cc1 compared byte-identical with archive payload.
SHA256:
- local.tar.gz: b915a5bcca87ea6dd034d9725564feefe173d4ef9a2959301d7c115885dae800
- cc1: a79ad30abc396954fe3220667613632270d2ca86a79f402cc9a10fa1d30c2fe7
- unchanged libgcc.a: 146472ccdf554efbce5df07aad61cc5f9c6d76c4c51eeaf8197b3020afcf3a77

## Repair priority and remaining historical failures

User requested compilation and linking failures before runtime-only
failures. Deduplicated historical-closure-v61c-audit-v1.tsv:
192 compile, 65 link, 2415 runtime (433 confirmed, 1982 unreplayed),
17 policy, 1 timeout, total 2690 outstanding. All 44 newly closed
historical failures are compilation failures. These are conservative
historical counts, not a fresh full sweep.

The remaining 192 compilation cells comprise 44 null-base member-offset
expressions (920928-4.c), 128 KCC-specific source compatibility cells,
and 20 missing hosted-library declarations or headers. The 65 link
failures are all missing printf, vprintf or putchar. The genuine
DAIMOS console adapter already exists, but requires a real output sink
and is not automatically suitable for standalone simulator tests.
See GCC-PDP10-DAIMOS-CONSOLE-LINK-20261123-V1.MD and
GCC-DAIMOS-CONSOLE-ARGV-GUEST-20261123-V1822.MD. Do not satisfy these
symbols with dummy functions or silently weaken the upstream oracles.
Null-base address probes in static-offset-v61c demonstrate inconsistent
raw offset versus encoded pointer coordinates; no v61d fix applied yet.
