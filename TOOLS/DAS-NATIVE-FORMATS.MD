# DAS native source and object formats

The authoritative current manual is `das/DAS.SIXMD`. Native DAS defaults to S6REC and accepts packed ASCII7 through `-A`; the native object writer supports DOBJ3. The current native command is one process, not a DAS1/DAS2 EXEC chain. The records below preserve the original ASCII7 and relocatable-object qualification; their earlier phase and object formats are historical.

## Packed ASCII7 source

Historical record: Native DAIMOS DAS packed ASCII7 input v1402.

Date: 2026-11-09.  Scope: resident PDP-6 assembler input correctness,
not KCORE code-size optimization or production toolchain installation.

### Source format and interface

Host DAS has long supported ordinary byte-oriented ASCII source, but
the native DAS phase previously assumed every source file was S6REC.
KCC produces native assembly in packed ASCII7: five 7-bit ASCII bytes
at bit positions 29, 22, 15, 8 and 1 in successive 36-bit words.
The low bit is spare and must be zero.  A final short word may have
zero-padded character slots; embedded NULs and trailing words after
padding are rejected rather than interpreted as a shorter file.

The native DAS driver forwards `-A` to DAS1 to select this packed
word format.  `-S` and the default still use canonical S6REC.  The
new ASCII7 decoder uses the same buffered word source as S6REC; the
per-file reader state is a union, not two independent resident
buffers.  No intermediate conversion file or new kernel ABI exists.

Native lexical comparisons now accept lowercase and uppercase
assembler keywords, operations and directives, while preserving
literal ASCII data in quoted strings and exact source symbol
spelling.  The existing S6REC behavior is maintained.  The feature
does not implicitly select ASCII7 based on file content; `-A` is
required for native KCC assembler output.

### Native PDP-6 regression

`daimos-testkit/tests/validation/das-native-ascii7-v1402` rebuilds
all three native DAS binaries using the accepted v1401 host KCC and
copies the DAS source under test storage, not into production.  It
builds an isolated complete 237-file grouped D6FS root with those
three DAS images and the five corrected v1401 KCC phases; `d6fsck`
reports CLEAN.  The guest runs against cloned media.

17 strict probes pass: explicit ASCII7, explicit S6REC, default
S6REC, exact DXR host/native comparisons, native KCC-generated
lowercase ASCII7 assembled directly by native DAS with exact
host-produced DXR equality, mixed-case quoted literal equality,
and rejection of three malformed input forms.  A hand-written
ASCII7 standalone assembly program is assembled with native DAS,
compared to the host image and executed via DAIMOS RUN; its exit
status is 7.  Every expected success and failure is checked by
the guest's returned process status, not merely a transcript match.

This confirms the direct KCC -> DAS assembler-source boundary and
native DAS -> RUN path.  It is **not** proof that a fresh native C89
program has been linked and executed.  Native DAS's relocatable
`-C` output path, native DLINK integration, independent -N KCC
host equality and exact 96K self-hosting remain separate release
gates.  No production or installed toolchain image was modified.

## Relocatable object output

Historical record: Native DAS relocatable DOBJ1 output v1405.

Date: 2026-11-09.  Scope: resident assembler object-generation
correctness, not KCORE size optimization or production installation.

### Native object path

The `DAS -A -C -O MAIN.DOBJ MAIN.A7` command accepts KCC packed
ASCII7 source and emits standard DOBJ1 relocatable object records.
The native DAS1 and DAS2 phases retain the existing streaming
DASIR2 architecture.  DAS1 exports its declared globals through
an object-only DASIR2 section and retains names in a scratch
wordfile.  DAS2 reconstructs those names, records local and
external RH18/LH18 relocations in another scratch wordfile, then
streams the code, data, definitions and relocation records to
DOBJ1.  The header is completed after the body and metadata have
been emitted.  No large resident symbol or relocation tables and
no intermediate host object conversion are used.

The ordinary S6REC/default and ASCII7 DXR output behavior is
unchanged.  Object-only phase state does not alter the normal
DASIR2 DXR wire format.  The DOBJ1 result remains compatible with
the native DLINK streaming reader and matches host DAS output
word for word on the tested fixtures.

### PDP-6 acceptance evidence

The versioned regression is `daimos-testkit/tests/validation/
das-native-dobj-v1405`.  The full grouped 237-file D6FS image
is staged separately, verified CLEAN, and run under PDP-6 SIMH
on cloned media.  The default 29-probe suite compiles five C89
modules natively: external-function caller/provider,
external-data caller/provider and a local-data reference.

All **29/29** probes passed on the original v1405 build.
Every packed ASCII7 and native DOBJ1 file matched the independent
host output.  Three complete native DLINK images matched the
host-linked goldens, and all three native C89 programs executed
with return status 7.  An independent single-program run passed
6/6.  A local-data-only clean-boot run passed 7/7.  The final
source rebuilt both host DAS executables without C89 warnings,
and the entire previous v1402 ASCII7/S6REC/quoted-literal/DXR
compatibility suite passed **17/17** on that source.

### Outstanding reliability and coverage

One full 29-probe retry using the final DAS binaries passed
16 probes but failed to finish the 17th: guest KCC stalled while
compiling the local-data C89 fixture.  The final native phases
differ from the originally accepted images only in source-line
diagnostic numeric constants.  The repeated sequence is *not*
accepted as reliable yet.  The stalled transcript was preserved;
diagnose cumulative guest memory/swap, D6FS scratch and process
lifetime rather than hiding the failure by rebooting between
each compile.  No production toolchain was installed.

Less common relocatable `.set` aliases and mixed LH/RH relocation
expression forms require targeted semantic tests.  The independent
unoptimized `-N` host/native comparison, 96K working-set limit,
robustness under media faults and complete native self-hosting
are separate open release gates.  The final KCORE resident-size
optimization remains deferred until all essential KCORE work
and integration acceptance are complete.
