# Native DLINK bitmap and local expressions V54

2026-12-11. Research only; production integration deferred. Uses the
current DAIMOS linker V53 packed-source candidate, not the legacy
native implementation. The V54 source reference is byte-identical to
V53, but its newly compiled object is 59 TEXT words shorter (3033 to
2974). Assembly differences are confirmed; the exact compiler/toolchain
change responsible is not isolated. Compare V54 paired builds only;
do not count the 59 words as a V54 transformation gain. Installed GCC
native71 -std=gnu99 -Os -fno-builtin -fno-common -march=pdp6 -mcpu=pdp6;
DAS -F -C. Tool and source hashes recorded.

## Variants (decimal words)

| Variant | TEXT | BSS | DXR image | DXR BSS |
| --- | ---: | ---: | ---: | ---: |
| Reference |2974|2757|5581|2803|
| Dynamic bitmap |2982|27|5589|73|
| SIXBIT octal scan |2955|2757|5562|2803|
| Local halfword expressions |2932|2757|5539|2803|
| Combined |2921|27|5528|73|

The 2731-word maximum relocation map becomes a one-word pointer and
an exact ceil(output_image_words/36) word calloc allocation. Existing
maximum and bitmap layout retained; zero-size write does not dereference
NULL (u_write_words_all contract). Allocation failure precedes output
open/truncation. Existing native command emits a single image and exits;
no general reusable multi-image lifetime contract. At 4096 output
words the bitmap needs114 heap words rather than2731 static words.
Actual net RAM savings depend on output size, allocator overhead,
other heap allocations and VM rounding; at maximum output size no
bitmap payload savings. Static image+BSS8384->5601, -2783 words;
53 fewer image words, 2730 fewer static BSS words. No measured heap
peak or timing claim. SIXBIT scanner reads the single validated
payload word, shifts six bits per digit, checks 020..027; six digits
fit 18 bits. Halfword expressions retain target 36-bit semantics.
No change to Policy or relocation admission logic.

All five stripped links pass DXRCHECK, same V53 DOBJ candidate and
historical shared libraries, --strip-unused --daimos-uuo-relax -b 020.
No fold plan. Native test uses actual linker source writer with
in-memory DOBJ/DXR I/O and an allocation stub. Reference/combined on
PDP-6/KA10 4/4 PASS. Exercises SIXBIT numbers lengths1..6, max value,
invalid digit and lengths0/7, relative and fixed-base output, TEXT/DATA
relocations crossing bitmap word boundary, exact two-word allocation
for38-word image and allocation failure before output open. Not a
real allocator/whole-tool guest test. No production edits or DSH work.

Research daimos-tools/research/p10super-p10fold-20261211-v54/:
patches, object/image measurements, input/tool hashes, native logs and
SQLite dsh-functions-super-fold-v54.sqlite3 (integrity ok).
Testkit tests/experiments/daimos-p10super-dlink-bitmap-20261211-v54.c
and .sh. No integration, install or merge.
