# GCC PDP-6 indirect field reconstruction prices (G5a3d5a, v183a)

## Defect and bounded correction

Existing pdp10_pdp6_field_ticks_v10 prices an anonymous local
nested SI MEM field reconstruction as HRRZ pointer fetch, TLO
selector and DPB/LDB through AC0. The pointer-fetch overlap
used the ordinary MOVE read schedule, not the HRRZ binary
read schedule. Type 166 reads AC before E for HRRZ, including
AC0 as the destination. Use PDP6_READ_BINARY_V7 (480 ticks)
for its core-bank overlap. This also corrects the already
priced unsigned extraction path. No instruction selection,
emitter, MD or scalar predicate change.

The same branch now admits explicit stores into a known
36-bit integer VAR/PARM/RESULT declaration with zero known
MEM offset and a legitimate ordinary nested SI address.
Existing alignment, packed-byte exclusion, side-effect,
width/position and unsigned-operation guards remain.
Ambiguous metadata, signed loads and the width-16 load
special case receive no new prices. Previously unpriced
nine-bit left field remains excluded. Do not interpret
this as a general scalar narrow-store extension.

For width nine at position 27, nominal HRRZ+TLO+DPB is
8471+5150+max(8403+75*8,8467) = 22624 ticks, plus the
HRRZ address overlap envelope:

| Pointer location | Additional ticks |
|---|---:|
| Register indexed, Y=0 | 0 |
| Y=1 | 80 |
| Y=2 | 60 |
| Y=16 | 0 |
| Symbol indexed, unknown relocated Y | 80 |

These are single-bank core-target estimates with fast ACs.
Independent word model validates 62496 samples and 176
additional HRRZ EA bounds. Byte model validates its 266400
samples and 400 components. No physical timing measurement.

## Recognition and execution evidence

10584 actual cc1 recognition/cost records per compiler:
seven pointer-location forms, seven metadata variants, six
width/position combinations, three operations and twelve
profiles (base/PDP-6, native71/raw72, O0/O2/Os). 80 newly
priced recognized full-word store forms, 48 corrected old
anonymous store prices and 36 corrected old anonymous load
prices. Other 10420 rows identical, including recognition,
volatile pointer/destination, alignment, offset, narrow
metadata and signed cases. Anonymous synthetic direct-symbol
pointer locations can already have a price despite failing
recognition; that prior discrepancy is not fixed here.

Separately invoke the actual unchanged output_bitfield_move
through GDB, with a pointer stored at 1(3), full-word
declaration metadata, and the nine- and eighteen-bit low
fields. Extract the actual three-instruction fragments from
the compiler output. They use HRRZ 0,1(3), TLO 0,01100 or
02200, and DPB 2,0 or LDB 2,0. Assemble them into a
generated preservation oracle with independent expected
word values and an adjacent guard word. One independently
reconstructed DXR/map, two guest executions. Each emulator
passes 72 preserving stores and 72 readbacks. The guest
oracle exercises the emitted instructions, not natural C
producer reachability.

120 ordinary semantic links and 240 AAP/SIMH runs PASS.
All 120 prior assembly/object/image/map identities retained.
All 20 archives and all 263 member instances source-rebuilt
byte-identically; 72 G3 objects recompiled identically.
568 MD definitions, 563 generated rows, 64 profile states
and six generated tables unchanged. Two retained-evidence
audits reproduce each price, semantic, emitter and G3-rebase
manifest. Initial exploratory GDB probe used the reserved
convenience variable name $ps, fixed in its disposable script.
No compiler defect from that probe construction error.

## Remaining scope

The optional ADDI reconstruction for PLUS(MEM,Y) is not
priced or proven reachable by this result. Other indirect
and uncertain-metadata forms, the old unrecognized anonymous
price domain, scalar fallback producer reachability and
alias/interference remain open. Pair operands, exceptional
RTL and G2/G5-G7 open. No new v176a frame/v177 provenance
replay, measured speed/RAM improvement, installation or
commit. DAS size deferred.
source_complete=false, deployment_ready=false.

Private candidate:
  HOME/tmp/gcc-task-g5-rebuild-field-v183.bVRLVwlp/prefix-v183a
Saved old backend: before-v183-pdp10.c in the same work root.
Final manifest: PDP6-GCC-REBUILD-FIELD-FINAL-20261205-V183A.json.
SHA256: adad35f19d10ee2ef4cf07a80d40ddbbc8767e1d9ef127e34d6dc2ac3b2862e7.
