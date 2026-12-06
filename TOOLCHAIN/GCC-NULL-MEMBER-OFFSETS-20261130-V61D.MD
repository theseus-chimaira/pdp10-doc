# GCC v61d: null-derived member offsets

Parent ffc8b360; compiler a52f1321; testkit eea0aeef.

## Repair

The historical 920928-4.c initializer expressions subtracted null
char pointers from null-derived member addresses. The previous front
end prematurely converted selected members to raw integer offsets or
encoded pointers and subsequently attempted runtime pointer subtraction.
Nested and array members also lost their original layout coordinates.

Preserve the constant member-reference tree through address-taking.
The target walks constant field and array selections rooted in a null
indirect reference. Native byte fields use the existing local pointer
layout rules; word-aligned, explicitly aligned, packed and union
positions retain the applicable declared layout. Integer offset
consumers and subtraction against null fold to C storage coordinates.
Pointer consumers instead materialize native P/S/Y representation.
The initializer checker accepts that absolute address without a
relocation. The ordinary nonnull address and difference paths remain
unchanged. No executable initialization, runtime helper, persistent
RAM, ABI or DAIMOS change.

The initial focused candidate corrected the original compilation group
but would reject some previously accepted static pointer initializers.
The final candidate preserves these pointer consumers and verifies
native pointer words independently of the compiler's subtraction
implementation. The walker rejects loaded bases, unrelated objects,
bitfields, nonconstant array indices and unsupported nonnative widths.
It does not generalize arbitrary null-pointer arithmetic. Non-byte-
aligned logical packed offsets and extended execution are not claimed.
A pre-existing runtime pointer-conversion discrepancy was observed in
a separate probe: casting a native halfword member to char pointer
could retain the halfword selector. That runtime-only issue is not
part of this repair; the new oracle decodes typed native pointers
instead of relying on that conversion.

## Verification

- Original 920928-4.c: 44 compile_fail -> 44 PASS.
- New gcc-null-member-offset-v61d.c: 44 compile_fail -> 44 PASS.
  Checks the unchanged historical table's member offsets, nested
  members, multidimensional arrays, negative offsets, offsetof,
  explicit alignment, unions and physical P/S/Y addresses.
- Registered test-gcc-null-member-offset-v61d.py: 48/48 negative
  diagnostics across four native CPUs and O0/O1/O2/Os. Loaded and
  unrelated bases and bitfield addresses rejected without ICE.
- Guard set 108 sources, 3528 exact keys: 2716 PASS, 648 compile_only,
  148 pre-existing run_fail, 16 pre-existing compile_fail. Every
  before/after status identical. Baseline 2548 newly replayed cells
  and 980 from accepted v61c guard and installed focused runs.
- Installed compiler focused replay 88/88 PASS; 48 diagnostic checks
  also pass. No full-matrix sweep or extended execution performed.

## Installation and evidence

Root $HOME/tmp/gcc-smallest-first-v60g.0NFRhx4h.
Final stage prefix-null-member-v61d-final; focused
null-member-accepted-focused-v61d; baseline null-member-guards-before-v61d
plus label-diff-guards-final-v61c and label-diff-installed-v61c; candidate
null-member-guards-final-v61d; installed null-member-installed-v61d.
Scratch independent probes in static-offset-v61c. Compiler-only
install-v61d/local.tar.gz extracted into PDP10_PREFIX and cc1 compared
byte-identical with payload.
SHA256:
- local.tar.gz: dc0f6bff3ee8140e5bbe36885dead13299d481c166fd52bf46472080f6c089bc
- cc1: 06d8e0b91a310f4cce0c2375eed841e886d17ae37386c8aeb1a8af8d2fd23386
- unchanged libgcc.a: 146472ccdf554efbce5df07aad61cc5f9c6d76c4c51eeaf8197b3020afcf3a77

## Remaining compilation/linking priorities

Audit historical-closure-v61d-audit-v1.tsv: 148 compile, 65 link,
2415 runtime (433 confirmed, 1982 unreplayed), 17 policy, 1 timeout,
2646 total. Historical counts, not a fresh full sweep. All 44 newly
closed historical cells are compilation failures. 96 of the original
244 compilation failures now pass. The remaining compile groups are
128 KCC-specific spelling cells and 20 missing hosted-library cells.

The 65 linker failures require real printf/vprintf/putchar providers.
Independent scratch hardware probes in console-device-probe-v61e
transmitted the actual character X and exited normally on PDP6, KA10,
KI10 and KS10. The first three use CTY device 0120; KS10 uses its
front-end output mailbox at 033 and the APR wakeup instruction.
The actual formatter and bounded output-error handling already exist.
A separate standalone provider and explicit testkit selection remain
necessary; the probe alone does not close any linker failures.
No dummy I/O implementations or source exclusions were introduced.

## Multiword scalar extent follow-up (v73)

See GCC-PDP6-ARCH-ABI-20261204-V73.MD. Correct full double/long-long
storage extents and native record constructor classification. New
48/48 execution configurations and original v61d 48/48 guard, plus
48 negative diagnostics, pass in the private v73 compiler.
