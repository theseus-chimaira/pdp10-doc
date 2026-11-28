# KCC v63d: packed aggregate expansion

Parent: v63c (8d41057). Compiler: f961ee7.
DAIMOS-testkit: 880bac7. PDP10-testkit: 8d7b473c.

KGEN retains expression lowering, allocation and pointer setup. After
draining the PCODE buffer, it emits a finalized packed operation.
A pending skip is rejected at this boundary. KOPT and integrated KCC
share the final emitter in ccpackedemit-v63d.h.

KPCODE7 adds record 25 with eight 36-bit words: operation, destination
AC, source AC, scratch AC, extent, operation-specific field, destination
bit offset, source bit offset. Operation 1 copies 9-bit bytes and
optionally clears 0..3 ABI padding bytes. Operation 2 builds a raw
3/4-word return image in AC1..AC4. Operation 3 copies bit fragments,
using a second scratch AC in field 5 and preserving unrelated bits.
Offsets are within the first containing byte. All prior record layouts
are unchanged; old stream versions are rejected.

The packed ABI repair keeps large aggregate expression values in a
native 9-bit byte-pointer representation. Calls convert temporary word
addresses at the producer; stack argument and return copies transfer
exactly the packed extent and clear only ABI-owned padding. This fixes
chained assignments and unaligned by-value arguments and returns.
Whole-byte copies use LDB/DPB followed by ILDB/IDPB: a 19-byte copy
body is 38 rather than 74 instructions. Bit-offset copies advance
containing-byte pointers and use read/modify/write for partial bytes.

## Native static image plus BSS (36-bit words)

| Stage | v63c | v63d | Delta |
| --- | ---: | ---: | ---: |
| KCC | 6268 | 6268 | 0 |
| KCPP | 30466 | 30466 | 0 |
| KPARSE | 65431 | 65431 | 0 |
| KGEN | 76343 | 76158 | -185 |
| KOPT | 25631 | 26080 | +449 |
| Total | 204139 | 204403 | +264 |

KGEN remains 10622 words above 64K. No peak runtime memory measurement
or execution of the native compiler itself has been performed. The
existing installed bootstrap was not replaced.

## Validation

The DAIMOS-testkit packed v63d differential passed 232 pairs, including
208 byte-identical assembly outputs, 20 successful PDP-6 program runs,
nine malformed record rejections and two incompatible version rejections.
The new targeted fixtures fail on v63c and pass on v63d in both modes.
Eight expected parser rejections cover two unsupported fixtures (packed
pointer members and GNU complex types) across two targets and modes.
No other guest failures. KPCODE byte totals: 63240819 to 62689279.
Assembly instruction-line totals: 441614 to 440146 (not linked sizes).
KPCODE format and exact double emission tests passed. All five native
executables built and linked.

Evidence: HOME/tmp/kcc-packed-v63d.g6zRo8, test-final.log,
native-bitcopy.log, native-bitcopy/, local.tar.gz.
The archive is staged only.

Remaining work: packed scalar load/store, wide bit-field handling,
register extraction, and bit-offset aggregate values larger than two
words in unsupported expression forms. Retain the existing semantics
and allocation constraints when relocating further expansion.
