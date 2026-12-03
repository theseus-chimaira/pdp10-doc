# PDP-6 runtime table validation and member classification v32

Testkit 9502a04f. Continues the native runtime archive audit in v31.
No compiler, emulator or runtime archive bytes are changed.

## Local byte-pointer adjustment tables

tools/test-gcc-pdp6-runtime-tables-v32.py reads the real DARC1
archive and validates %BADL6, %BADL7, %BADL8, %BADL9 and %BADLH.
For width S, let N=floor(36/S), i and j be zero-based byte slots,
and d the signed word-coordinate difference. Canonical local pointers
have P=36-S*(slot+1), the same size, and zero I/X fields. Subtraction
followed by MULI with factor 2*N yields the mathematical product
2*N*((j-i)*S*2^30+d). The product fits the signed pair domain and
the initial pointer difference fits the signed word domain.

The checker partitions each slot pair's complete difference range
[-262143,262143] at product high-limb boundaries (radix 2^35).
On each interval the high limb and product sign are constant. The
signed low limb, shifted right once, has slope N with respect to d.
The independent expected byte difference is N*d+i-j. Thus checking
the correction at the endpoints establishes equality throughout the
interval, rather than enumerating millions of identical affine cases.
The comparison is in hardware byte slots, before the C storage-unit
conversion for halfword pointers. It does not cover malformed or
indirect/indexed pointer words, or extended-address pointers.

All 134 intervals pass, covering 50,855,839 slot/difference combinations.
The 268 endpoint witnesses are also executed by the real SUB/MULI/ASH/ADD
sequence, using the extracted archive tables, on both PDP-6 AAP and SIMH.
All pass. Every table is a data-only member. The local 9-bit and halfword
tables are retained compatibility tables; current ordinary local lowering
uses the coordinate arithmetic instead. Direct validation does not imply
that the compiler currently selects these two tables.

## Remaining callable helpers and classification

misc/compat/gcc-pdp6-runtime-helpers-v32.c directly calls __gcc_bcmp
with equal buffers, high-bit 9-bit bytes, differing order, offset
buffers and zero length. It also calls __clear_cache, the no-cache
compatibility routine. Both tests pass on AAP and SIMH. The test runner
verifies archive providers, CRT entry, exact symbol maps and relocated
initialized image words; no substitute helper is supplied.

The seven remaining previously unextracted libgcc members are classified
as follows:

- Four extended-address table members: %BADX6, %BADX7, combined
  %BADX8/%BADX9, and %BADXH. Data only, no relocations or entry.
  The compiler selects the extended-address table family only under
  TARGET_EXTENDED. Its arithmetic content is not certified here.
- Combined __CTOR_LIST__/__DTOR_LIST__: four BSS words, two per
  empty list, no initialized code or data. No C++ startup certification.
- __clz_tab: 256 packed nine-bit data entries, despite being in TEXT.
  Every entry equals the host bit length of its index. PDP-10's
  longlong.h uses local counting loops rather than this generic table.
- __udiv_w_sdiv: the generic no-sdiv_qrnnd dummy, exactly MOVEI 1,0
  and POPJ 17,. It does not compute a quotient/remainder. The target
  has no sdiv_qrnnd macro and the archive contains no reference to this
  stub. Do not treat it as a working public division helper.

The checker verifies the structural classification and absence of
archive undefined-symbol references to all seven members. This is a
bounded review of the native bare-target archive, not certification
of arbitrary external assembly or all language/runtime options.

| Archive | v31 extracted | v32 extracted | Classified separately |
| --- | ---: | ---: | ---: |
| libgcc | 45/56 | 49/56 | 7 |
| libc | 13/13 | 13/13 | 0 |

Thus all 56 libgcc members are accounted for in the native archive
review. Extraction and the bounded tests do not establish exhaustive
execution coverage. No new arithmetic defect was reproduced.

## Evidence and outstanding work

Final AAP evidence: HOME/tmp/gcc-pdp6-runtime-tables-v32.9judvk5x.
Final SIMH evidence: HOME/tmp/gcc-pdp6-runtime-tables-v32.iwq996bx.
Both use the unchanged v31 private libgcc SHA256:
c367541f8cc17ebcdacc3ad1c2c5870f16d040252c98103e40dd389ebcf00c3c

Registered test: gcc-pdp6-runtime-tables-v32. Script ownership:
709 scripts, zero issues. No new full semantic matrix rerun.

The native member-classification milestone is complete. Next finish
the remaining address, allocation, comparison and exceptional cost
consumers, and the supported raw-72 arithmetic/runtime validation.
Integrate outstanding native arithmetic changes before the final clean
build and comprehensive regression/deployment gate. The source and
archive reachability review must be refreshed against that final build.
No installed-tool or DAIMOS source change; no push. Deployment remains
NOT READY.
