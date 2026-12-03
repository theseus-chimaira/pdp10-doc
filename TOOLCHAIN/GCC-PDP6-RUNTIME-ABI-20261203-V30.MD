# PDP-6 native libgcc arithmetic ABI v30

GCC 13162b08; testkit 7c006bce. Continues the v29 completion
audit with direct tests of the real compiler-owned archives.

## Correctness

The generic libgcc2 negation, multiplication, three shift helpers
and find-first-set treat a doubleword as two independent 36-bit
limbs. The native 71-bit PDP-10 integer ABI instead has a radix
2^35 low limb with a copied sign bit. Direct calls to these
helpers therefore failed even though ordinary compiler-expanded
arithmetic had passed the selected semantic suite.

For native 71-bit PDP-10, __negdi2 and __muldi3 now use the
compiler's unsigned pair arithmetic expansions, avoiding signed
overflow in modular results. __ashldi3, __lshrdi3 and __ashrdi3
use the corresponding native shift expansions. __ffsdi2 masks
the copied sign bit, counts the 35-bit low limb and then the high
limb if necessary. The other-target and raw-72 implementation
branches are unchanged. The replacement objects contain no
recursive helper references; the emitted arithmetic sequences
were also inspected. The correction does not introduce an
alternative arithmetic implementation into ordinary generated code.

| Member | Old text words | Corrected text words |
| --- | ---: | ---: |
| __negdi2 | 9 | 9 |
| __muldi3 | 92 | 34 |
| __ashldi3 | 32 | 6 |
| __ashrdi3 | 33 | 3 |
| __lshrdi3 | 32 | 7 |
| __ffsdi2 | 22 | 18 |
| Total | 220 | 77 |

The six corrected members save 143 text words when considered
together. This is a member-size comparison, not a claim that
every linked application saves those words.

## Direct archive validation

test-gcc-pdp6-runtime-abi-v30.py generates separate guests for
28 runtime entry points using independent host integer reference
words and the existing exact floating-point rounding oracle.
It covers word unsigned division/modulo, signed/unsigned SF/DF
and word/pair conversions, the shared libc KCC DF/pair conversion
entries, pair comparison, negation, multiplication, shifts and
all 71 first-set bit positions. Every call checks raw result words,
AC10..AC16 and SP. Only the upstream startup object and oracle
object are explicit linker inputs. No exit/abort or libc substitute
is supplied. Archive provider, link map and initialized image words
are checked with the v29 independent link replay routines.

The original archive fails exactly the six corrected helpers
(22/28 passes). An initial exploratory test used the wrong spelling
for __floatunsidf; the registered test uses the correct symbol.
The corrected archive passes 28/28 on each of PDP-6 AAP and SIMH,
852 oracle calls per emulator. These bounded direct tests are not
an exhaustive arithmetic-domain or raw-72 validation.

The corrected private archive was constructed from the existing
56-member archive by replacing only six objects compiled using
the current private cc1 and the libgcc makefile's target flags.
The remaining archive member bytes were retained. No full clean
runtime rebuild has been performed. The corrected archive reproduces
all 920 prior semantic link maps and initialized DXR2 images exactly;
no new full semantic execution sweep is claimed. None of the six
changed members was extracted in that earlier suite.

The direct test exercises 24 distinct libgcc members and one libc
member. Combined with v29 extraction evidence, 34/56 libgcc members
have now been linked in the two suites (not necessarily executed
in full), and 1/13 libc members. Remaining members include checked
arithmetic, abort, byte pointer adjustment tables, cache/constructor
compatibility entries, clz table, gcc_bcmp and udiv_w_sdiv. Classify
nonrequired members rather than treating every archived data table
or compatibility function as mandatory executable code. Validate
the remaining required members and actual memory/string libc
operations next. Checked-arithmetic tests from v20 used a separate
termination oracle; production archive abort behavior still requires
verification.

## Evidence

HOME/tmp/gcc-pdp6-runtime-v30.XfXDMRzG (private replacement archive,
original and corrected test logs, build commands and emitted code).
Registered baseline: HOME/tmp/gcc-pdp6-runtime-abi-v30.ptvwq3kz.
Registered AAP: HOME/tmp/gcc-pdp6-runtime-abi-v30.89j6blqb.
Registered SIMH: HOME/tmp/gcc-pdp6-runtime-abi-v30.71g27cyr.

Original libgcc SHA256:
afeb6d6357e2065027fe1ca3e975f3f62fa657d31551ad524c72b57f516679c9
Corrected libgcc SHA256:
f6ec8fd758399a35dcb15ad55ab29e90bc4f3c8752dc3796c3117eb14be25463

Script ownership: 707 scripts, zero issues. The new registered test
is expected to expose the old archive failures until the corrected
toolchain is installed. No installed tools, libc or DAIMOS source
changed. Existing pending native subtraction/division worktree
changes remain outside the commit. The v29 hash-bound source review
will need refreshing before final deployment. Deployment NOT READY.
