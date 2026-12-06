# GCC PDP-6 preserving field-store pricing (G5a3c, v178a)

## Bounded cost correction

The v175a compiler recognizes masked low-nine-bit insertion and
QI/HI subreg low-field insertions into SI memory, but both cost
hooks return unknown. Direct plain register ZERO_EXTRACT stores
already use the field-price helper. V178a adds a shared helper
pdp10_pdp6_field_store_ticks_v178 in pdp10.c, consumed by both
SET and combine-pattern costs. No MD or predicate change.

Require SI memory with ordinary direct SYMBOL_REF address,
a nonvolatile aligned word, scalar acceptance, actual
VAR/PARM/RESULT integer declaration of precision 36, and known
zero MEM offset. Match the precise existing masked AND 511 or
narrow SUBREG and explicit right-field width/position contracts.
The full-word declaration excludes the v175 destructive
narrow-slot shortcut. Reuse the existing literal-byte and
halfword-store constants; do not extend to other metadata
or address forms.

| Template | Nominal ticks | GCC units |
|---|---:|---:|
| Masked nine-bit insert / DPB | 13167 | 13 |
| QI subreg insert / DPB | 13167 | 13 |
| HI subreg insert / HRRM | 8216 | 8 |

Independent word timing oracle validates 62496 samples.
Byte model derivation validates its 266400 samples and 400
components; the direct core DPB with a nine-bit low field
uses max(12523+75*8,13167). HRRM uses the independent
ordinary halfword model. These are nominal Type 166 fast-AC
single-bank timing estimates, not physical measurements.

## Qualification

480 synthetic recognition and cost records per compiler:
ten metadata/address shapes, four RTL forms, twelve profiles
(base/PDP-6, native71/raw72, O0/O2/Os). Twelve previously
unpriced records gain the expected estimates (three forms
in four active profiles). Other 468 records unchanged,
including the plain insertion and narrow, missing, field,
offset, unaligned, indexed, volatile and unflagged controls.
Recognition identities unchanged; synthetic probes alone
do not establish general producer reachability.

120 exact image/map regression links, 240 AAP/SIMH runs PASS;
all 120 prior assembly/object/image/map hashes identical.
All 20 archives and all 263 member instances rebuilt from
source, matching previous bytes. All 72 G3 objects recompiled
identically. The 568 MD definitions, 563 generated rows, 64
profile states and six generated tables remain unchanged;
only backend source and cc1 identities differ in the MD
inventory. Two retained-evidence audits reproduce each of
the cost, semantic and G3-rebase manifests.

No measured RAM/speed improvement in this corpus. No new
guest matrix for the v176a frame suite or v177 provenance
trace on this compiler; those remain prior compiler evidence.
Uncertain-metadata and indexed/indirect field/store forms,
general predicate fallback reachability, alias/interference,
pair operands and exceptional RTL remain open. G2 parent
and G5-G7 open. No production installation or commit.
DAS size deferred. source_complete=false, deployment_ready=false.

Private candidate:
  HOME/tmp/gcc-task-g5-field-price-v178.nPdMOz2l/prefix-v178a
Saved old backend: before-v178-pdp10.c in the same work root.
Final manifest: PDP6-GCC-FIELD-PRICE-FINAL-20261205-V178A.json.
SHA256: 0fcc446630efca79f6765a92aea8d4f60b3f3db89ac1f321d8211105d62d1100.
