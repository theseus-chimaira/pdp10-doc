# KPARSE 55K total-static relocation and consolidation (v67f)

## Result

Native PDP-6/GAS DXR linker section census, in 36-bit words:

| Phase | TEXT | DATA | BSS | Total static | Change from v67e |
|---|---:|---:|---:|---:|---:|
| KCC/KCPP | 33367 | 803 | 3137 | 37307 | +697 |
| KPARSE | 54766 | 753 | 767 | 56286 | -4234 |
| KGEN | 54652 | 588 | 1063 | 56303 | 0 |
| KOPT | 25421 | 765 | 3805 | 29991 | 0 |

KCC and KCPP remain byte-identical aliases. All five images pass
dxrcheck; the instrumented linker outputs compare byte-identically
with the ordinary build. The parser is 34 words below the 55K
(56320-word) total-static target and 1058 below 56K. Combined static
reduction, counting the merged frontend only once, is 3537 words.
With the existing 1040-word loader/startup/stack overhead and 1K
alignment, KPARSE starts in 56K, leaving 8K in a hypothetical 64K
user address-space budget. This is not a measured peak working set
or proof of fitting alongside a resident kernel in 64K physical RAM.

## Relocation boundary

The native non-debug KPARSE is now a worker. KCC/KCPP owns option
interpretation, indirect-file expansion, CPU and language profile
selection, pathname decomposition and output naming. Its normal
in-process KCPP path transfers already-normalized settings through
a private KPC1 launch manifest on /SCRATCH. The manifest contains
bounded octet fields and length-prefixed paths, not pointers or
native C structures. A zero input length terminates the list.
The worker checks the header, ranges and paths, consumes and
unlinks the private manifest, and performs parsing/KIR generation.
Standalone KPARSE invocations relay through KCC with EXEC rather
than retaining another resident process. KGEN continuation remains
an EXEC. The native worker rejects paths outside the private
/SCRATCH/KCC<octal-pid>.CFG namespace. Manifest file I/O and relay
latency have not been benchmarked.

The launch format is independent of KPT/KIR/KPCODE. An experimental
canonical UCN transfer and KPTC format recovered too little memory
to justify the extra boundary complexity; it was discarded. KPTB
and its raw identifier checks remain unchanged. The compact parser
token class/precedence table was retained.

## Consolidation

- Remove unreferenced native parser driver/backend globals and
  the parser's filename decomposition object.
- Merge redundant packed-pointer promotion paths and common
  diagnostic recovery paths; use contiguous operator families
  where they exactly match previous ABI classifications.
- Binary-only parser runtime: three file slots in addition to
  stdin/stdout/stderr, sufficient for manifest, KPT and KIR;
  drop unused ASCII/SIXBIT input and output machinery.
- Reduce chained hash caches (not declaration limits) to 127 type
  buckets and 128 symbol buckets. Keep 16 initial static nodes,
  allocate overflow in blocks of 32 nodes without the redundant
  per-node diagnostic index and check word. Derive indices on
  demand. This trades more hash collisions and more frequent
  small allocations against substantially lower static/overflow
  memory; timing and peak heap are not measured.
- Native build dependency list includes the new manifest header.
  No new hard language, symbol or AST capacity limits.

## Validation

Native link and DXR validation passed. Hosted launch regression
uses production frontend and worker C code with an EXEC/unlink
shim, and compares KIR for PDP-6/KA10/KI10/KS10 under -O/-n.
Eight KIR identities, multi-file and indirect-file relay,
malformed-manifest rejection, normal continuation and cleanup
passed. The full hosted phase identity gate passed on the final
candidate, including 24/24 UCN linkage profiles. Actual native
EXEC, scratch filesystem I/O and
native peak memory have not been exercised end to end.

Evidence: TMPDIR/kcc-parse-reloc-v67f.FV4wVv (v67e.patch,
native-first through native-tenth-v67f.log, final DXRs/maps,
identity-sixth-v67f.log, identity-final-v67f.log and
launch-regression-v67f.log). The launch regression is registered
in PDP10-testkit as kcc-parse-launch-v67f.
