# DLINK dead code elimination

Host DAS, DARC and DLINK support opt-in function-level TEXT reachability
in addition to whole-object elimination. Ordinary objects remain atomic.
The host `pdp10-objdump -h` displays explicit TEXT regions.

## Producer contract

The bare PDP-10 GCC target and host KCC (GAS dialect) accept
`-ffunction-sections` and `-fno-function-sections`. The former emits
`.gcstart` and `.gcend` around complete functions. Host DAS also accepts
these directives in hand-written assembly. They designate independently
movable, nonempty, nonnested TEXT intervals, not labels inferred from
instruction patterns. Entry paths must be relocatable or explicitly
rooted. No implicit fallthrough between regions, hidden absolute address
references, or dependence on their relative layout is permitted.

DOBJ1R and DOBJ3R extend their corresponding formats: header word five
LH is the number of regions; each trailing metadata word contains the
original TEXT start in LH and length in RH. Intervals must be sorted,
nonoverlapping and within TEXT. Relocations and definitions retain their
original object offsets. Existing files without region metadata keep
their existing magic (including W, A and X suffixes). R also permits
weak bindings and the integer ABI tag, and requires a region-aware
reader. DOBJ2 does not support R.
Unlisted TEXT, DAS bracket literal pools, DATA and BSS remain opaque.

## Linker behavior

`--strip-unused` starts with entry points (or the implicit initial TEXT),
`--keep-symbol NAME` and `--keep-imports FILE`. It follows relocations
from live regions and opaque contents, including local labels, pointers
in DATA, weak/strong binding and archive extraction. Named nonzero
TEXT addends and displaced WORD36 anchors conservatively retain the
provider layout. Dead relocation sites and definitions are discarded;
surviving addresses and valid folding rules use the existing TEXT map.
Without the option metadata does not alter linking.

This applies to ordinary DXR only; extended P10X, absolute external maps,
MRES and XIP remain excluded. Native DAS/DLINK/DARC/OBJDUMP are not
qualified for the R format. The feature is not enabled by default in
DAIMOS builds. This is not arbitrary binary rewriting or literal/data GC.

## Scoped host qualification

On 2027-01-01, newly built host GCC and KCC candidates passed the
source-linked DAS/DARC/DLINK region test: 71 operations, including
local/static references, cyclic dead code, data callbacks, weak rebinding,
archives, malformed metadata, no-op word alignment, fixed-base DOBJ3
WORD36, fixed and relocatable DXR, fold interaction, and both compiler
output paths. No-strip compiler fixtures were byte-identical to their
unmarked controls. Four additional PDP-6 AAP executions of the GCC and
KCC fixtures (baseline and stripped) halted and returned the expected
result through the DATA callback, for 75 successful operations in total.
The 29 legacy whole-object link cases also passed.

A PDP-6 GCC HEAD link using the existing userspace build and freshly
compiled `libc/text.c` and `libc/u.c` (same source and normal build
optimization flags) eliminated 16 TEXT regions, saving 693 words.
Initialized image: 2040 to 1347 words (-34.0%); TEXT: 2039 to 1346;
BSS: 45 words unchanged. The unmarked baseline matched the existing
HEAD DXR byte for byte, and both unstripped outputs and maps matched.
Both stripped and baseline DXR passed dxrcheck. This is structural link
acceptance, not execution of HEAD in a DAIMOS guest.

Tests: `make -C daimos-testkit test-dlink-strip-regions`. To exercise
new compiler candidates as well, set `GCC_GC` (GCC driver), optionally
`GCC_GC_BUILD` (directory containing the candidate cc1, ending in slash),
and `KCC_GC` (host compiler). Set `AAP_GC` to the PDP-6 AAP batch
executable for the four execution checks. Evidence on DevSpace2:
`$TMPDIR/dlink-regions.6e1pcpp_` (tests),
`$TMPDIR/dlink-regions.hr_ofgb_` (HEAD) and
`$TMPDIR/dlink-strip-test-v76.mb4o97ke` (legacy tests).
Native support, broader userspace/guest tests and default build integration
remain unqualified.
