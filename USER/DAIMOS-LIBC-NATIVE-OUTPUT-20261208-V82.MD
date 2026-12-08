# DAIMOS native output archive members (V82)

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

Tests: daimos-libc-native-output-20261207-v82.c/.sh,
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
