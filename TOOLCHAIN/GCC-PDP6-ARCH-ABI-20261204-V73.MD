# PDP-6 architecture selection and D-compatible ABI qualification v73

Task F2 CLOSED in its focused domain. GCC baseline 1966cc54; private
v71 driver and final v73 cc1. Continues the F1 representation decision
in GCC-PDP6-NATIVE-DF-REPRESENTATION-20261204-V70.MD. Native arithmetic
helpers are not yet integrated; F3-F9 and Task G remain open.

## Architecture contract

The driver and cc1 share the canonical names and capability rows in
`gcc/config/pdp10/pdp10-cpu-names-v71.h`. Normalize case, remove hyphens,
resolve existing aliases and validate the resulting name. Driver
canonicalization precedes specs and multilib selection and retains the
last option of each CPU-option kind. Explicit -march and -mtune override
the respective defaults supplied by -mcpu, regardless of relative order.
This fixes an existing disagreement where cc1 let -mcpu override explicit
-march but CPP selected the latter. The same canonical names feed CPP,
cc1 and future runtime selection. Unknown effective names are errors,
including direct cc1 invocations, not a silent fallback to the base.

| Options | Architecture | Explicit tuning |
| --- | --- | --- |
| none | base | default |
| -march=pdp6, -march=166, -march=PDP-6 | 166 | default |
| -mcpu=pdp6 | 166 | 166 |
| -mtune=pdp6 | base | 166 |
| -mcpu=pdp6 -march=base | base | 166 |
| -mcpu=ka10 -march=pdp6 | 166 | ka10 |

Default tuning implementation is unchanged. Existing pdp10, KA/KI/KS/KL,
SC and XKL names remain supported. CPP emits one architecture macro;
SC models get the KL10 repertoire macro and their exact CPU assertion.
The existing TARGET_166_NATIVE predicate remains the implementation
selector, with explicit 166 distinguished from default/base CPU_166.
No separate floating selector or flag. Retired -mpdp6-float is rejected;
use -march=pdp6 instead. Explicit -mgfloat is rejected for native 166,
including a trailing -mdfloat (existing sticky G-format policy).
G-format policy on other architectures and unrelated KA10/no-float
placeholders are unchanged. No new runtime selection is exposed in F2.

## C representation and calling layout

The F1 choice is retained: canonical 62-bit packed D-compatible double,
two 36-bit words, copied sign, excess-128 positive exponent and 71-bit
packed two's-complement negative representation. Nine-bit C bytes:
float occupies 4 bytes, 27 significant bits; double occupies 8 bytes,
62 bits, 4-byte alignment. Default four argument ACs, double return in
AC1:2. Existing stack layout, structure/union representation and varargs
contract retained. Integer ABI selection (native71/raw72) remains
independent. No float.h, DF constant encoding, DOBJ/DARC metadata,
libgcc or libc changes. C scalar rounding/folding consistency remains F3;
full conversion and runtime qualification remains F4-F9.

## Compiler storage-coordinate repair discovered by F2

The ABI probe found a pre-existing error in `struct { char c; double d;
char tail; }`. Direct field access correctly used word offset 3, but
offsetof(tail) returned 8 instead of 12 bytes and a static member pointer
was relocated to word offset 2. The address-size helper counted the
36-bit addressable unit as the complete 72-bit object. Static constructors
also emitted an extra word after a narrow trailing field: ordinary real
and multiword integer records were rejected by native-layout
classification, flushed the legacy byte buffer, and then reserved the
same tail padding again. Arrays of such initialized records consequently
had incorrect physical strides. v72 corrected initializer extent; v73
also corrects the native-record classification and expression extent
walker. Use the complete TYPE_SIZE for multiword scalars; native real and
integer records and qualifying word-aligned native subrecords/arrays use
their declared coordinates and extents. Native partial-byte padding is
therefore emitted before final word flush, not as a second reservation.
Other packed/non-native and bitfield paths are retained. The change
corrects emitted storage, not the declared calling ABI or data format.
No guest, header or assembler workaround.

## Verification

- 162 effective architecture/alias/tuning cases, both integer ABIs.
  CPP macros and archive pathname verified; all 162 generated assemblies
  identical to canonical independent options on the unmodified v59
  compiler. These are control source comparisons, not a CPU-wide sweep.
- 24 rejected option/phase checks across driver -E/-S and direct cc1;
  unknown names, retired option, incompatible G-format. Other permitted
  G-format preprocessing controls retained.
- 32 mixed base/native translation-unit executions: two directions,
  native71/raw72, O0/O1/O2/Os, AAP/SIMH. Exact double argument, return,
  structure member and variadic pair checks; all paired DXRs identical.
- New gcc-multiword-member-offset-v72.c: 48/48 configurations. Exact
  offsets, static and dynamic member pointers, nested record array
  stride, stores and adjacent multiword values. Base/PDP6 AAP, PDP6/KA10/
  KI10/KS10 SIMH, both integer ABIs, four opt levels.
- Existing gcc-null-member-offset-v61d.c: 48/48 adjacent configurations;
  its 48 negative diagnostics pass. Initial new test failed on all 48
  configs at the static-pointer read after extent-only correction;
  final v73 fixes the constructor classification as well.
- Test inventory 2697 matrix sources, 595 unique special entries, zero
  unowned sources; script ownership 741 scripts, zero issues. Corrected
  a pre-existing das-relative-layout-v46 manual registry profile label;
  no DAS source or test behavior changed.

Permanent testkit scripts `test-gcc-pdp6-arch-v71.py` and
`test-gcc-multiword-member-v72.py`, registered manual; the semantic
source is registered for the qualified GCC profiles. Evidence in HOME/tmp:
- pdp6-task-f2-v71.maEUAJzL (build-v71.log, build-layout-v72.log,
  build-layout-v73.log, layout-before-v71.s, layout-offset-v72.s,
  private prefix-v71 with final cc1).
- gcc-pdp6-arch-v71.j34h9f17 (final selection and mixed ABI).
- gcc-multiword-member-v72.pkoy2_e0 (extent-only failing stage).
- gcc-multiword-member-v72.t2cw4fvg (final 96 executions).
- Private SIMH v67 from F1. Candidate driver SHA256
  a69aad36c486dee67c74a95662ac2d730b9dc8f73508d2dd6ebcf4f93eec1868;
  cc1 SHA256 c9f24b4b79d6d496a521b8fc15185286f4174eeebca67ee1ede24475683c434a;
  specs SHA256 9d0b68c1f288a997b951f9a707487add7e29c2ef9e30861e98f2b8280f237414.

No production installation, full cross-processor sweep, physical
hardware qualification, commits or pushes. F3 next: audit constant
encoding/folding and the Type 166 scalar rounding boundary without
changing the selected D-compatible representation.
