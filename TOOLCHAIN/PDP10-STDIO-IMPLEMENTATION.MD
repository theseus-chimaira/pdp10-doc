# PDP10 STDIO IMPLEMENTATION

Historical implementation and qualification reports. Original source identities, measurements and scope are retained; old archive names are historical, not installation aliases. See PDP10-COMMON-FREESTANDING-LIBC.MD for the current archive contract.

<a id="portable-dformat"></a>

## Portable D-format buffered stdio v3 (v59v)

KCC 325a20b; GCC 6c259f63; testkit c2cda283. Completes the
floating-format part of the v59u sprintf cohort. Both compiler
trees have identical p10stdio-format-v2.c, p10stdio-format-v3.c
and p10stdio-float-v3.h source copies, compiled separately with
their own private va_list ABI. The v3 wrapper enables the new
code conditionally; independently rebuilt v2 archives compare
byte-identical to their previously installed counterparts.

The optional libp10stdio-v3.a and p10stdio-format-v3.s are
installed in each compiler's freestanding directory by the
normal build/install rules. The semantic runner now selects v3
for the four buffer interfaces. Explicit integer-only links can
continue selecting v2. The core C archive and DAIMOS console
code are unchanged; v2 and v3 are alternative providers, not
archives to be linked together. Neither requires heap, mutable
static storage or operating-system I/O. The callback sink in
v3 is available to future console work; no console implementation
is claimed here.

The finite portable D-format magnitude is M*2^(E-128-62), with
62 fraction bits. Decode raw words and normalize the negative
two's-complement representation using unsigned 36-bit operations.
Build an exact decimal coefficient in seventeen base-10^9 limbs,
scaling with powers of 2 (up to 64 per multiplication) or 5
(up to 25), with a decimal point offset for negative exponents.
The maximum 190 factors of five require fewer than 152 decimal
digits, so the 153-character buffer covers the entire finite
format. All limb products fit an unsigned 36-bit word. No native
FP arithmetic or wide integer division is needed. Round once
in decimal, nearest with ties to even, retaining the original
negative sign even when rounding yields zero. Carry propagation
can change the decimal exponent; general notation is selected
after rounding. Fixed, general and scientific formats f/F,
g/G, e/E support default and explicit precision, width, the
existing flags, and bounded-buffer counts. Trailing zero removal
and alternate form follow general-format rules. V3's bounded
buffer repeat counts discarded padding without visiting each
discarded character. Callback sinks continue emitting each byte.
Oversized return counts are rejected. There is no IEEE special
value support, hexadecimal FP format or long double formatter.

Workspace arrays are 17 target words and 153 nine-bit characters
(39 words), or 56 words together, excluding scalar locals, ABI
frames and call stack. No claim of measured maximum total stack
depth or runtime speed. Host archive sizes: KCC v2 17912 bytes,
v3 33040; GCC v2 11008 bytes, v3 22072. These are serialized
object archives, not linked text sizes. Keep v2 selectable for
memory-constrained integer-only consumers. A program selecting
v3 pulls the complete floating-capable formatter, even if its
runtime format strings happen not to contain floating directives.

Final acceptance against the installed v3 archives/assembly:
54/54 original sprintf cells PASS, including the twelve %.0f
indirect call cases and eight default %f many-argument cases.
The two historical struct-ret-1.c cells were previously weak
passes; the new companion includes the unchanged original
source, checks exact full output, genuine vsprintf return count
and returned structure for both direct and indirect calls.
All 66 companion cells PASS. Independent Decimal-generated raw
D-format oracle (42 cases plus four buffer/ABI guards) passes
66/66 GCC/KCC profiles, including exponent endpoints, rounding
ties and sticky bits, 190-digit precision, signed zero output,
notation selection, flags, bounded output and million-character
zero-capacity count. The generator verifies the frozen generated
source. V3 integer boundary guard passes 22/22 KCC profiles.
Total 208/208 selected guest cells PASS. Both real v3 DARC
extraction tests PASS, with negative links without the archive
failing as expected. Selector's 34 controls and installed core
runtime audit PASS. Original sweep sources/limits unchanged.
Existing KCC const-discarding string prototypes cause two
warnings in the independent archive client; not a formatter
failure. No native self-host, exhaustive all-bit-pattern test,
mixed private va_list, extended-mode or DAIMOS console claim.

The original 404 link-failure cohort now has 184 confirmed
runtime passes, 24 corrected invalid registrations, and 196
unresolved/unverified cells. All 54 original sprintf cells are
now accepted, including the two previously weak passes with
independent stronger coverage. No fresh full-matrix sweep.

Evidence: `$HOME/tmp/pdp10-float-stdio-v59v.rYuylGHS`,
replay-v1/v2, oracle-v2, struct-v2, boundary-v2, archive-v2.log,
kcc-build-v1/v2.log, gcc-build-v1.log, and v2 parity copies.
Installed incremental install-v2/local.tar.gz SHA256:
`4e0cf8b9a2ed1d30b4ce7e7ffdb3715b55f521187592bac3a81eb9d916c4ea34`.
Installed KCC v3 archive SHA256:
`3e161d1b5222dfe350bc9544ea5df32524fb616c615681c576a8f839d8f89363`.
Installed GCC v3 archive SHA256:
`05e9b0b94d594f0e14039c8bbffb38c467546524ee2e5c04c36118173aa30631`.


<a id="source-consolidation"></a>

## PDP-10 stdio source consolidation v329

2026-12-08. Common source KCC 72fd96a, GCC 6a0dc378, testkit
83d0bf1e. All published. No installed archive or compiler changes.

The four libgcc archives are static CPU/ABI combinations: base
and PDP-6 native arithmetic, each native71 and raw72. The two
integer ABIs remain separate. A native71 private conversion
member in common libp10c-v2 is excluded from raw72.
GCC and KCC share common memory/string/conversion and allocator
sources; math and stdio may require compiler-specific binary
implementations. The installed heap native GCC and KCC members
have exactly identical text, data, BSS, symbols and relocations;
only integer ABI metadata differs (71 vs untagged). Do not retag
objects or infer raw72 suitability from untagged metadata.

The old GCC-only buffer formatter and shared v2 formatter had
duplicate implementation. Preserve the three existing link
profiles, but remove GCC's 328-line p10stdio-format-v1.c.
The canonical KCC runtime/libc/p10stdio-format-v2.c now supports
P10STDIO_BUFFER_ONLY_V329: exclude callback fields and entry
point, preserve compact buffer overflow handling and internal
symbol names. The callback and floating profiles are unchanged.
The native and raw72 GCC build recipes both select this source.
v3 already includes the common implementation with float support.
All three profile names remain valid, with no silent ABI change.

Fresh real archive builds with installed GCC v322 reproduce all
six historical-source archives byte-for-byte, across both integer
ABIs. Historical sources recovered directly from Git commits
e18fc827 (GCC) and e10e46f (KCC). Both KCC v2/v3 objects also match
the historical-source rebuild exactly. New testkit regression links
the new archives with the actual driver-selected libgcc and
installed libc, independently reconstructs images/maps, and
executes 36 base/PDP6, native71/raw72, O0/O2/Os, v1/v2/v3 integer
buffer fixtures (v3 also checks %f). 72 AAP/SIMH runs PASS.
Ownership 1349 scripts, zero issues.

Installed versus freshly rebuilt formatter TEXT words, same for
each integer ABI:
  v1: 894 -> 962
  v2: 928 -> 996
  v3: 1786 -> 1972
The increase is present even when compiling the old source with
the new compiler; consolidation adds zero words. These are member
sizes, not peak stack or complete image size. Keep the smaller
installed archives until runtime size/quality reconciliation.
Compiler/private va_list distinctions remain. A future unified
link interface should separate optional floating support from
integer-only code; ordinary static archive selection cannot infer
the runtime format string, so explicit float-profile selection
remains necessary unless a different verified mechanism is used.
Do not collapse distinct ABI/profile contracts just to reduce
archive count. No full runtime/Phase G rebind, no KA10 work.

Manifest: pdp10-testkit/manifests/
PDP10-STDIO-SOURCE-CONSOLIDATION-20261208-V329.json
SHA256 b7bc28d58038107ab6f2802a9ab1e3ebd63d9c2c570c55c70a95b40c1d689931.
Evidence: HOME/tmp/pdp10-libc-consolidation-v329.5IBUQnYg.

<a id="gcc-buffered-stdio"></a>

## GCC PDP-10 freestanding buffered stdio, v1

### Scope

The GCC 3.2 pdp10-dec-none target has a real freestanding
stdio.h and a separate libp10stdio-v1.a archive. It does not
borrow KCC's sprintf variadic-argument assembly entry.
GCC's own built-in va_list ABI is used throughout.

Installed paths:

    $PDP10_PREFIX/pdp10-dec-none/include/stdio.h
    $PDP10_PREFIX/lib/gcc-lib/pdp10-dec-none/3.2/freestanding/libp10stdio-v1.a

The GCC source is
gcc-pdp10/gcc/config/pdp10/freestanding/p10stdio-format-v1.c. This historical
implementation was removed in v329; the compact profile is now
built from the canonical shared KCC runtime/libc/p10stdio-format-v2.c.
See PDP10-STDIO-IMPLEMENTATION.MD#source-consolidation.
The normal GCC build stages the header, archive, and assembled
formatter as p10stdio-format-v1.s. Compilation is C89 with
PDP-6-safe base instructions and -Os. No hidden heap or
writable static data is required.

### Available buffer interfaces

- sprintf and vsprintf: unbounded, caller-owned output storage.
- snprintf and vsnprintf: size-bounded, return would-be output
  length excluding the terminating NUL.
- Integer bases 10/8/16, signed/unsigned values, characters,
  strings, pointers, width, precision, flag characters and
  ordinary short/long integer qualifiers.
- Nine-bit target char and 36-bit target int/long.

This is a memory-only subset of stdio. Unsupported floating
formatting returns -1 instead of producing invented digits.
There is no FILE, stdin, stdout, stderr, fprintf, printf,
putchar, or file-stream API yet. Those must depend on actual
DAIMOS or other operating-system I/O facilities, not fake
test stubs. No stream interface is claimed as implemented.

### ABI and regression results

Real GCC target simulations pass on PDP-6, KA10, KI10 and
KS10, at both -O0 and -O2, for the comprehensive buffered
formatting regression. The unchanged historical GCC P1
920726-1.c original also PASSes with the actual formatter
and target strlen/strcmp across those CPU/opt profiles.
The production DARC archive is extracted with the genuine
DOBJ linker.

The normal pdp10-testkit compiler matrix selects the
installed GCC formatter for these four memory-formatting
entry points without altering KCC's library selection.

The original 920726-1.c ignores uninitialized returned
objects, so separate initialized scalar/struct-return
assertions remain necessary. The associated GCC variadic
scalar-return defect is not repaired by adding stdio.

The local source of truth for the formatter and its
limitations is:

    gcc-pdp10/docs/P10-STDIO-FREESTANDING-20261120-v1.md

Actual P1 source hashes and simulator report evidence are
verified in the testkit. This is GCC toolchain functionality,
not a DAIMOS kernel change.


<a id="gcc-target-character-stdio"></a>

## GCC B11 target-character stdio and stack effective addresses

Date: 2026-12-01. Compiler c79fac2f; testkit e8d9feba.

### Defects and implementation

The last eight original historical GCC failures were the optimized
stdio-opt-1/2/3 tests. The original source fixtures and their aborting
private definitions are unchanged. The standalone console and stream
adapters remain real hardware-backed output, not dummy stubs.

The front-end format checker used host strlen-style storage traversal
on packed 9-bit target strings. The parser now advances by the
literal's host storage stride, decodes full logical target characters,
and checks ASCII grammar membership without truncating the ninth bit.
Offsets and array extents remain in target units. No decoded copy of
the format string is allocated.

The printf and fprintf optimizers recognize immutable, complete
narrow format literals by logical characters. They retain exact
argument counts and refuse to discard extra argument effects,
value-used calls, writable literals and unsupported formats. When
removing a trailing newline for puts, they preserve the original
string representation flag and terminate a full target character.
The fputs fold uses the existing bounded target C-string reader,
including offsets, empty strings and unsigned single characters.

The format changes alone recovered four failures. The remaining
four reached a conditional branch comparing an ordinary stack
address with raw AC17. GDB/RTL evidence: stdio-opt-1.c insn 442
is an effective-address load after register elimination. Its old
RTL describes a simple SP copy; later copy propagation replaces
the destination by SP, losing the left-half pushdown-count
distinction. At the reload boundary the local stack-address move
RTL is canonicalized to the existing UNSPEC_ADDRESS/MOVEI form.
Invalid equality notes are removed before hard-register optimizers.
The matching peephole retains the effective-address representation.
Extended addressing behavior is not changed by the normalization.
The generated address load does not add a new target helper.

### Verification

- Exact eight-cell historical replay: 0/8 baseline, 4/8 with format
  repair only, 8/8 with the stack-address repair as well.
- All 12 admitted historical stdio cells and 44 newly admitted
  gcc-stdio-fold-v1.c cells pass on the final staged and installed
  compiler. All 56 exact transcripts match; all installed target
  assemblies match staged. The new fixture passes on the baseline
  too; it guards real console output, pointer/argument effects,
  high ninth-bit characters and failure propagation.
- Host checker exercises valid and invalid formats, character
  offsets, width/precision, positional conversions, scansets,
  extra arguments under -Wno-format-extra-args, used returns, and
  writable literals. The original compiler fails valid-format
  diagnostics; candidate and installed pass.
- Adjacent focused guard replay: 560/596 pass on both revisions;
  445 positive assemblies identical and 115 changed. The same 36
  stackvar-pointers.c compiler ICEs reproduce on both revisions.
  GDB locates the pre-existing crash in pdp10_expand_ADDR_EXP at
  pdp10.c:18737, stack_struct_char7. This is a separate P0 repair.
  No test reclassification or profile removal.
- Test inventory and script ownership pass. No full testkit sweep.

### Memory and installation

Measured DXR image word deltas: historical stdio-opt-1 -9..0,
stdio-opt-2 -25..-2, stdio-opt-3 +49..+113. The new regression
gains 19..48 words. These are whole linked-image deltas, including
the selected real runtime functions. Adjacent guard images change
by 0..+3 words, with no BSS change in measured cells. No target
runtime or installed library source modifications. No peak stack,
execution speed or extended-section acceptance claim.

Installed cc1 matches the staged SHA256:
93e090f90ecbcaabe550940e63f7c7adf1f7f577a8cd4ca73e8f9f73c0a0436a.
The normal build helper installed the incremental rebuild from
the previous clean build. The driver hash is unchanged.

Evidence: pdp10-testkit/manifests/PDP10-GCC-B11-STDIO-20261201-v1.tsv.
Raw stage, exact replays, logs and previous installation backup:
$HOME/tmp/gcc-b11-repair-v1.COSbwU.

Original historical 2280-cell repair cohort closed. Of the later
679-outcome installed failure baseline, 52 have recovered and
627 remain queued, including the 44 separate DAS-dependent outcomes.
The 36 existing guard ICEs are an additional cohort.

