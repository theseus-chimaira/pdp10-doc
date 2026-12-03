# PDP-6 production abort and archive validation v31

GCC f6ad76c7; testkit c2ee59d6. Continues v30.

## Library entry-point correction

The bare-target abort.asm used ENTRY abort. In DOBJ this exports
the symbol and sets the object entry index. DLINK selects the first
explicit entry in the linked objects, including extracted archive
members, otherwise the image base. The ordinary test startup does
not declare an explicit entry. Consequently extracting abort could
make the guest start at abort rather than the CRT. The initial
archive-backed checked-arithmetic probe encountered this defect:
even normal-return tests could report success after just one HALT,
with the zero-initialized status word unchanged. Those runs are not
accepted as validation.

abort.asm now uses .globl abort. Its code and public callable symbol
are unchanged; the DOBJ entry index changes from one to zero. This
corrects the library's metadata rather than overriding the linker
entry in the test. No assembler, linker or CPU changes are needed.
The v7 audit now parses the DOBJ entry index and verifies the linked
DXR2 entry and actual reported start. All 920 retained v28 cells
also pass the enhanced entry-aware replay. The v30 direct helper
runner checks the entry and passes again (28/28, 852 calls on AAP).

## Production checked arithmetic

tools/test-gcc-pdp6-archive-v31.py reuses the v20 exact host-integer
cases for 36-bit and 71-bit arithmetic. It compiles each with the
native and portable base profiles at O0/O1/O2/Os, using -ftrapv.
The only explicit objects are the test and ordinary CRT. No abort
substitution or helper assembly is supplied. The CRT sets status
one before calling main. An overflowing expression must halt before
main returns; an unexpected normal return gives status two. Safe
cases must return zero and satisfy the existing arithmetic oracles.
The permanent runner additionally sets a volatile evaluation-entry
marker and verifies it at termination, so an early abort before
evaluation cannot pass. It checks exactly two HALT sites in these
small images (CRT and archive abort), real archive extraction,
symbol map, relocated image and the startup address 01000.

All 768 cells pass on AAP: 464 expected overflow terminations and
304 ordinary results. All ten checked helper members and production
abort are extracted across the matrix. The original v30 archive
startup failure and the prior entry-blind audit are now addressed.
No new arithmetic failure remains in this tested domain.

## Compiler-owned libc

The same runner compiles seven existing or supplemental fixtures
with native PDP-6 at O0/O2/Os, using -fno-builtin and GNU C99.
Only the CRT and compiled test are explicit objects. The actual
compiler-owned freestanding libc archive supplies the functions.
The tests cover partial and aligned word copies, guard bytes,
overlapping moves in both directions, 9-bit fills, first-mismatch
ordering, string search and span, raw byte-copy/fill/compare, and
bounded string copy/concatenation and tokenization. The new
gcc-pdp6-archive-string-v31.c covers strncpy, strncat, strcspn and
strtok, including truncation, padding, empty sets and continuation.
All 21 AAP cells pass with verified archive extraction and exact
link replay. These are bounded tests, not exhaustive libc coverage.

## Cumulative archive membership

| Archive | v29 | v30 | v31 |
| --- | ---: | ---: | ---: |
| libgcc members extracted | 13/56 | 34/56 | 45/56 |
| libc members extracted | 0/13 | 1/13 | 13/13 |

The 11 remaining libgcc members contain seven adjustment-table
symbols (%BADL9, %BADLH, %BADX6, %BADX7, %BADX8, %BADX9, %BADXH),
the combined constructor/destructor lists, __clear_cache,
__clz_tab, and the remaining compatibility helpers __gcc_bcmp and
__udiv_w_sdiv. The constructor/destructor and other symbols may
share an archive member; the authoritative count is the member
offset, not the number of names. Validate required byte-pointer
tables and classify data and nonrequired compatibility routines.
Extraction alone is not proof of every path being executed.

## Evidence and limits

HOME/tmp/gcc-pdp6-runtime-v31.R6OxQHhc: private replacement abort
object and archive, exploratory runs, and registered test logs.
Registered checked: HOME/tmp/gcc-pdp6-archive-v31.7xjmo12p.
Registered libc: HOME/tmp/gcc-pdp6-archive-v31.wchjbh8b.
Entry-aware v30 replay: HOME/tmp/gcc-pdp6-runtime-abi-v30.novvxs5l.

Corrected private libgcc SHA256:
c367541f8cc17ebcdacc3ad1c2c5870f16d040252c98103e40dd389ebcf00c3c
Unchanged compiler libc SHA256:
c45afd2b2d1c14a4d1dc16089a777a8ff79c08c72e11d727277421d4fe2ebfef

Script ownership: 708 scripts, zero issues. The private archive
reuses the v30 member bytes apart from the corrected abort entry.
No full clean runtime rebuild, full new semantic sweep or new SIMH
checked/libc sweep is claimed. The pending native arithmetic changes
remain untouched, and raw-72 validation and remaining cost consumers
are still open. Installed tools and DAIMOS source remain unchanged.
Deployment remains NOT READY.
