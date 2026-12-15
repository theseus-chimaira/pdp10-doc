# DAIMOS LIBC OUTPUT

Historical DAIMOS libc implementation and qualification reports. Original measurements, source identities and experimental scope are retained. The historical DSH candidate sizes and archived source names are not current production claims.

<a id="formatted-output"></a>

## DAIMOS libc formatted output, v33

### Representation

The PDP-10 C ABI uses 9-bit characters and 36-bit words.  Signed
long long carries **71 value bits** in two words, including a
duplicated sign bit.  This is distinct from double: the two-word
software D-format occupies **72 bits**, with a sign, an 8-bit
biased exponent, and 62 fraction bits (27 in the first word and
35 in the second).  The other bit of the second word copies sign.

The v33 assembler converter consumes both D-format words and
produces an unsigned 36-bit magnitude plus a separate sign.
It does not reinterpret the floating operand as a 71-bit integer.

The KCC source distinguishes PDP-6 and KA10 floating-operation
modes.  Static code generation of 5.0, -2.5, 0.5, 3.5,
33554432.0, -0.25 and 8589934592.0 produces identical two-word
constants with KCC targets pdp6, ka10, ki10 and ks10.
This establishes constant encoding agreement, not full runtime
operation equivalence.  KA10+ dynamic-float guest validation
remains open.

### Implementation

DAIMOS/userland/libc/ contains:

- sprintf-v33.s: KCC variadic assembler entry, preserving AC1/AC2
  named parameters and the stack-resident unnamed parameters.
- dformat-f0-v33.s: integer-only conversion and nearest, ties-to-even
  rounding of portable two-word doubles for zero decimal places.
- printf.c: shared printf/vprintf and sprintf/vsprintf formatter,
  with character-device and caller-buffer sinks.
- Makefile: archive rules for these objects.

The entry and converter use only PDP-6 integer instructions; neither
requires later processor opcodes or hardware floating arithmetic.
The implementation handles ordinary integer/string/character
conversions and width flags.  Floating formatting is currently
limited to explicit %.0f and %.0F for magnitudes fitting a 36-bit
unsigned integer.  Other floating precisions return -1 instead
of silently supplying incorrect text.  A full decimal formatter,
large magnitudes, and IEEE-style exceptional values remain future
work, not claimed functionality.

The earlier hosted-libc work reuses real malloc/calloc, tightens
allocation overflow checking, provides abort via the DAIMOS exit
syscall, adds isspace, and implements console printf/vprintf.
No test-only fake formatter or allocator is involved.

### Tests

The test code resides only in daimos-testkit:

- tests/validation/daimos-sprintf-float-v33.sh
- tests/validation/daimos-sprintf-float-v33.c

Both real DAIMOS/PDP-6 guest probes passed:

1. Unmodified upstream pdp10-testkit test 930513-1.c calls
   sprintf through a function pointer with %.0f and 5.0,
   checking that the two-byte result is 5 followed by NUL.
2. The v33 fixture checks zero precision, negative numbers,
   halfway ties, fixed width and sign, function pointers,
   return lengths, and larger values through 34359738367.

The expanded guest run was stored in versioned local directory
$TMPDIR/daimos-sprintf-float-v33-29055.

Do not claim native KA10+ floating-point correctness from these
PDP-6 executions.  If a target selects a distinct representation,
use a distinct conversion helper rather than duplicating the
entire formatting engine.

### 2026-12-04 correction (v108)

The exponent limit now accepts 36 rather than 35, as required by the
unsigned 36-bit magnitude contract above. Rounding carry out of that
word is rejected with -1. The converter remains 95 TEXT words with no
DATA/BSS and unchanged stack and calling convention. The full rounded
magnitude range is 0 through 68719476735. The public precision remains
explicit %.0f/%.0F only. Nine KCC/GCC base/GCC PDP6 caller-library
combinations pass actual DAIMOS guest tests, as do the two separate
GCC integer console adapter controls. See
TOOLCHAIN/GCC-PDP6-DAIMOS-FORMAT-20261204-V108.MD. The new regression
lives in daimos-testkit, test-daimos-float-libc-v107.


<a id="native-output"></a>

## DAIMOS native output archive members (V82)

Four independent native libc archive members implement existing APIs:
`puts-v1.s` (u_puts, 20 TEXT), `put-s6-v1.s` (u_put_s6, 24),
`put-uint-v1.s` (u_put_uint, 12), and `put-octal-v1.s` (u_put_octal,
29). No DATA/BSS. u_puts uses a 9-bit local byte pointer; counted
SIXBIT uses a primed six-bit pointer and RH length. Both preserve
zero/null and first-write-error semantics. Decimal conversion reuses
V80 u_uint_s6 and the counted output entry; three local record words.
Octal aligns the requested low bits and shifts once per digit, retaining
leading zeros and validation of digit count 1..12. No changes to u_putc
or its text sink, syscalls, or public C declarations. The libc archive
build defines U_LIBC_NATIVE_OUTPUT only for u.c; ordinary explicit C
builds retain the existing fallback. Rebuild dependency on Makefile/u.h.
No installed archive or production shell change.

Private V82 retains V81 non-output objects and removes the three old
output bodies from its already audited u object. It replaces the fixed
DSH u_put_s6-like wrapper by a native tail call to u_put_s6 for valid
0..64-character strings. The legacy 65/66 malformed lengths still call
DSH's old getter and emit -1 at positions 64/65; no silent behavior
change. Null and >66 return -1. Native wrapper 31 TEXT including this
fallback. u object TEXT289->179, dsh_s6 TEXT137->132, four new archive
members total85 TEXT. Linked initial11063->11031 (-32), image017465->
017425, BSS003762 unchanged. Both DOVL02 manifests validate in each
variant; no objects stripped. STRIP roots import u_puts earlier from
the archive, changing member order/addresses and therefore DXR and
bundle identities, not the size. Do not claim byte equality across
normal/strip. Both variants run the full minimal regression.

Native GCC/KCC SIMH full and AAP curated checks PASS for 9-bit string
alignments, counted tags, dirty padding, empty/null, lengths 0..180,
DSH malformed lengths, decimal top bit and octal all widths, and
injected output failures. Matched GCC AAP whole curated fixture using
exact old DSH output bodies plus compiled old libc u_put_s6:
1525065->1333791 instructions (-12.54%). This is not elapsed system
time. Both normal/GCC-kernel and STRIP/KCC-kernel full minimal suites
120/120 each, CLEAN; PS12288 not peak. V81 replay still uses old
output bodies; separate current archive build needed for V82/V83.

Unselected sink experiment: bounded signed counters alone increase
residual u TEXT179->184, remaining-count write loop reduces it to169.
Only object size measured; do not retain before syscall/error and
speed qualification. Patch in testkit.

Tests: daimos-libc-native-output.c/.sh,
daimos-dsh-output-speed-20261208-v82.sh,
daimos-dsh-output-link-20261207-v82.py, native wrapper fixture.
Evidence HOME/tmp/dsh-output-v82.oRBWfE, dsh-output-link-v82.q_zv0h4t,
dlink-strip-dsh-v76.hsb9eurd, libc-native-output-v82.TZEBao,
dsh-output-speed-v82.CpiPCl, edcore-dsh-live-v4-gcc-off.3hx2eB,
edcore-dsh-live-v4-kcc-off.TcdpCh.
Normal DXR 15a91c465fe3eb9f8419468ce64eb53783c220265ba8d134e84e3807efe4bd01
Normal bundle 8d3317478edd8b310a17e8192cebb471a6abe2c17ff4dccfa6c97378d4c08736
STRIP DXR bbaacba9d5ac4b1db8fce0944709c04bec1ab470bee05c23d0309b15a7ccaa02
STRIP bundle 8150a97c66f28cd23c5f5bff4513909be773581dade0e6dd4656e442d447d66d

No standard/native KCC shell/full pressure qualification, install or
commit. V54 remains the accepted production shell.


## Canonical native output regression (2026-12-14)

The canonical daimos-libc-native-output.sh runner passes its four
GCC/KCC and PDP-6 SIMH/AAP configurations. Original C fixture unchanged.
The experimental comparison assembly retains its historical source
identity. No production output implementation change.
