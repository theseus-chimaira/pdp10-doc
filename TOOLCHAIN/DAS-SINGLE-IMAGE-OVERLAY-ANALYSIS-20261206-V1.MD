# DAS single-image reference and native overlay region analysis
2026-12-06 v1

## Scope and reproducibility

This records completed static region analysis and a non-installable
single-image reference repair, not a working overlay loader. The baseline
was DAS c48ba8e with the existing dirty source (SHA256
2679ab2d71c740b4975e6e99213a4ffd50b671c2a1c26372209f100a764dcd5b).
The final source SHA256 is
484597cb8f0970596019799fd8a26cad940ad3a6c2b6fba968318a78bcdff21f.
Source snapshots, tool hashes, build commands, exact objects, maps,
graphs and test logs are retained at:
`/home/theseus/tmp/das-overlay-analysis-20261206-v1.aVf9Gc`.
The native build used the installed KCC and DLINK, KCC flags
-Pgnu99 -O -x=pdp6 -m=gas, host DAS -F -C, DLINK
--daimos-uuo-relax -b 020. No target execution is implied.

## Single-image repair

The existing das_native.c all-in-one build was broken: emission spill
members and bitmap routines were compiled only for DAS2, and the
internal IR reader only when the optimizer was enabled. Restore native
emission support to every native build with pass 2. Keep the private
inter-program DASIR3 export/import out of the single-image build.
The existing internal IR replay now retains one asmctx across layout and
emission. Native object mode is initialized, DOBJ writer selected, and
relocation scratch opened for DXR or DOBJ as appropriate. Repetition
scratch is closed when the expansion stack has unwound; symbols,
literals and internal IR survive the transition. No phase EXEC or
DASIR3 transfer is needed in this reference.

The target `make native-single-reference-v1` builds an oversized
non-installable DXR and full DAS label map. Ordinary native builds
remain the original three images. The experimental image must not be
deployed before overlay and physical-memory acceptance.

## Static native memory measurements

Decimal 36-bit words, with the historical 1024-word stack reservation.

| Image | Initialized image | BSS | Stack | Total |
| --- | ---: | ---: | ---: | ---: |
| Launcher | 378 | 0 | 1024 | 1402 |
| DAS1 | 16333 | 839 | 1024 | 18196 |
| DAS2 | 14177 | 641 | 1024 | 15842 |
| Single reference | 21147 | 971 | 1024 | 23142 |

The preexisting DAS1 process exceeds 16384 by 1812 words.
Single reference exceeds it by 6758 words. These are not physical
high-water results and omit additional kernel-side/rounding costs.
All four final DXRs pass format validation. The final reference label
map is unchanged by the subsequent host-phase1 guard correction.

## Map-based graph

The testkit analyzer
`daimos-testkit/tools/das-overlay-regions-20261206-v1.py` combines
original KCC assembly, optimized DAS -L symbol offsets and DOBJ
section counts. It reports named address spans, named data/code
references and static PUSHJ/JRST transfer edges. It verifies all
section words are accounted for. The spans can include local tables,
compiler helper code and implicit literals; they are not individually
isolated function sizes. The graph is not a dynamic call or liveness
proof. Six indirect/unclassified PUSHJ sites remain to audit.

| Object | TEXT | DATA | BSS | Named regions | Reference edges |
| --- | ---: | ---: | ---: | ---: | ---: |
| DAS1 | 16160 | 5 | 839 | 227 | 697 |
| DAS2 | 14004 | 5 | 641 | 210 | 582 |
| Single | 20974 | 5 | 971 | 274 | 919 |

The native phase images have 137 same-named text regions, spanning
8018 and 7608 words respectively. Same name does not imply identical
machine code. Static named-reference closure in the single image:

| Root(s) | Text span words |
| --- | ---: |
| pass1_file | 14979 |
| Additional resolve_forward_assignments region | 215 |
| pass2_ir + fill_literals | 12067 |
| output_finish + output_finish_object | 1817 |
| Layout/emission shared closure | 7992 |

A naive complete-layout overlay alone, plus measured other initialized
words (173), BSS (971) and stack (1024), would already model 17147
words, 763 above the cap even before resident orchestration outside
that closure and loader/rounding overhead. It is not a viable split.
Closure sizes are estimates on the current monolithic compiler output;
relinking/partitioning can change code and literal allocation.

The source expansion functions pass1_file, pass1_rept_body,
pass1_macro_invoke and pass1_iter_body contain recursive paths. Cutting
macro/repetition invocation and capture roots from the layout graph
excludes 1536 named-span words, but cannot simply evict their callers.
Avoid overlay switching on every ordinary source statement. A resident
continuation/dispatcher with safe return points or explicit frame
resumption is required. Cold macro/iteration processing is a candidate,
as are post-layout resolution and final output. Share only genuinely
necessary resident code; duplicated disk code is acceptable if RAM
or execution cost improves. Do not equate 7992 shared closure words
with an unconditional resident-core requirement.

## Static data lifetime inventory

The single reference BSS consists of 317 words asmctx, 232 include-path
storage, 65 repetition record, 64 each for include line, line, temp,
output buffer and phase/literal line, 36 file slots and one mode word.
Total 971. DATA is five words. Persistent asmctx includes symbol
heads/cache, literal store, locations, entry and relocation state.
The macro expansion stack, include paths and repetition scratch cease
to be needed when pass1_file returns; the repetition record remains
used by internal IR decoding. The 64-word output queue and literal
line buffer must not alias while emitting. The source callback
pointers and recursive frames require audit before any eviction.
Do not place persistent scratch file handles or symbol state in a
replaceable code window. These are static lifetime observations, not
an instrumented maximum-stack or full alias proof.

## Qualification

The testkit directory
`tests/validation/das-single-reference-20261206-v1` compiles the actual
native C with host mock monitor word-file I/O and independently compiles
the frozen phase pair. The two paths produce byte-identical output in
26 cells: six source families (simple, macro/repetition, forward
assignment, literals, sections, 600-symbol source) times ASCII7/S6REC
times DXR/DOBJ, plus two DOBJ3 WORD36 cells. Successful output leaves
no private scratch files. The first fixture iterations incorrectly
omitted the S6REC type field and used decimal 8 for an octal BLOCK
operand; the final fixtures correct both. No guest or target memory
claim follows from the host mock.

Host fast DAS suite passes on the repaired reference source. Frozen
24-extra-opcode and native literal-buffer, scratch-path and phase-name
checks pass on both baseline and candidate. The historical v1882
host-compiled phase1 membership check exposed an existing invalid
obj_extended access in a configuration without that member; guard the
reset exactly as the member declaration is guarded. All 390 membership
rows now pass. The older v1877 frozen nonbase oracle still fails on
ADJBP (expected base, actual nonbase) on both baseline and candidate;
v144 intentionally changed the strict profile (see
GCC-PDP6-DAS-BASE-ENCODING-20261205-V144.MD). Do not reinterpret that
historical oracle as a current CPU-policy acceptance gate. Current
policy oracle reconciliation remains open.

The full historical regression matrix, native guest bootstrap, physical
RAM/stack trace, overlay runtime, linker overlay layout and actual
performance are not accepted. No production installation or commit.
