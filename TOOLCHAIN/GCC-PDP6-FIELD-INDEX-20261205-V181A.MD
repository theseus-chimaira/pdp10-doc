# GCC PDP-6 indexed preserving field-store pricing (G5a3d3, v181a)

## Cost correction

Extend pdp10_pdp6_field_store_ticks_v178 from direct symbols to
ordinary nonzero indexed register addresses with bounded integer Y.
The original full-word integer VAR/PARM/RESULT declaration, known
zero MEM offset, scalar acceptance, word alignment and side-effect
guards remain. The three masked/subreg low-field insertions use
the same preserving instructions as the explicit field output:
DPB for nine bits, HRRM for eighteen bits. The shared existing
pdp10_pdp6_field_ticks_v10 now supplies these costs for both hooks.
No new pricing table, MD definition, scalar predicate or output
template. Both local byte-pointer printing and halfword output
use the ordinary word address convention in this restricted case.

| Template | Direct ticks | Indexed ticks |
|---|---:|---:|
| Masked QI DPB | 13167 | 14578 |
| QI subreg DPB | 13167 | 14578 |
| HI subreg HRRM | 8216 | 8216-8296 |

The indexed DPB model uses the existing core-pointer/core-target
indexed component (13273), 75*8 width correction and 705 carry
allowance. This is a conservative nominal estimate, including
the allowance even for zero displacement. HRRM uses the existing
binary-read bank overlap schedule. 62496 independent word timing
samples, 266400 byte samples represented by 400 model components,
and 128 additional indexed halfword EA bounds checked.
Not a physical timing measurement or general address-chain proof.

## Qualification

1392 synthetic recognition/price records per compiler: 29
metadata/address combinations, four forms and twelve profiles.
Eight newly covered indexed addresses (including frame and
ordinary register, +1/+2/+4/+8/+16 and -1) times three templates
in four active profiles give 96 corrected records. Other 1296
records identical, including direct-symbol prices and ordinary
plain insertion. Alignment explicitly checked. Missing, narrow
or wrong metadata, nonzero or unknown offset, volatility,
unaligned, unflagged, AC0, symbolic-indexed, indirect and
absolute address cases receive no new prices. Recognition
unchanged. Synthetic RTL is not proof of natural reachability.

120 exact links and 240 AAP/SIMH executions PASS; all 120
assembly, object, image and map identities unchanged from v180a.
All 20 archives and all 263 member instances source-rebuilt
byte-identically. All 72 bounded G3 compiler objects recompiled
identically. The 568 MD definitions, 563 generated rows, 64
profile states and six generated tables remain unchanged.
Two retained-evidence audits each reproduce the pricing,
semantic and G3-rebase manifests. No new dedicated guest
matrix for every synthetic address or v176a/v177 replay.

Remaining symbolic indexed addends, indirect reconstruction,
uncertain metadata and general scalar fallback reachability
remain open, alongside alias/interference, pair operands,
exceptional RTL and G2/G5-G7 reconciliation. No measured
speed/RAM improvement, installation or commit. DAS size deferred.
source_complete=false, deployment_ready=false.

Private candidate:
  HOME/tmp/gcc-task-g5-field-index-v181.a5tnl84O/prefix-v181a
Saved old backend: before-v181-pdp10.c in the same work root.
Final manifest: PDP6-GCC-FIELD-INDEX-FINAL-20261205-V181A.json.
SHA256: 38744a78d6fc3e261267d47d3326ffd9ca3af9e01bd7205e79acfb88caa447b6.
