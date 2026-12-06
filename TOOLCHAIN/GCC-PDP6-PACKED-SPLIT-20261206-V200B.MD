# PDP-6 GCC early packed word store splitting (v200b)

## Defect and repair

The old late movsi alternative 10 split an unaligned 36-bit packed
word after reload. It used AC0 for the shifted first fragment, then
output_bitfield_move reconstructed a memory-held byte pointer in AC0,
destroying that fragment. The v186 synthetic collision was not proof
of a natural C producer.

The local movsi expander now recognizes the established packed
FIELD_DECL metadata contract, requiring an actual full-word field,
and emits two physical ZERO_EXTRACT stores before optimization and
reload. Source and address use ordinary allocated pseudos. A
memory-held pointer is fetched once with HRRZ, with any local
displacement reduced modulo 2^18. Fresh physical word MEMs retain
volatility without the misleading original subobject attributes.
Encoded symbolic selectors are stripped before word slicing, matching
the old printer's word-coordinate convention. No stack spill
workaround, additional fixed register, ABI or runtime change.

The two ordinary movsi recognizers reject a remaining full-width
crossing local SET. The local late emitter and direct AC0-source
reconstruction have fail-loud guards: neither is a valid producer
of the repaired sequence. The extended-address path is retained.
Malformed narrow metadata and natural late producer reachability
are not claimed to be newly qualified.

## Actual producer injection and qualification

Inject real packed FIELD_DECL metadata using GDB at actual movsi
expansion of a volatile C store. The old negative control injects
the corresponding nested MEM at final output. It reproduces
exit 1 / fail_id 1 on AAP and SIMH, including the actual sequence
MOVE 0,2; LSH 0,-022; HRRZ 0,(1); TLO 0,02200; DPB 0,0.

Twelve candidate configurations: base/PDP-6, native71/raw72 and
O0/O2/Os. Each contains 24 injected functions: all three nonzero
byte positions, seven indirect displacements (0, +/-1, +/-262143,
+/-131072), plus three direct controls. Six source words per
function exercise masking, guard preservation and a pointer word
with nonzero left-half bits. 12 independently replayed DXR/map
links and 24 fresh candidate guest passes. Two additional old
control executions reproduce the expected failure. These are
synthetic producer tests, not 288 naturally reached C failures.

The first injection harness also intercepted O0 parameter spills
and requested non-byte positions that the C front end rounded.
It was corrected to intercept volatile stores only and to use
actual 9/18/27-bit FIELD_DECL positions.

All 700 previously qualified natural configurations recompiled
byte-identically; 1400 earlier guest results retained through
checked ancestor manifests and original artifact identities.
All 20 runtime archives / 263 members source-rebuilt identically,
and 72 G3 objects remain identical.

Three of 568 MD definitions change: movsi, *movsi_cache and
*movsi_nocache. No definition is added or removed. All six
generated tables reproduced using the unchanged generator binaries.
Three table hashes change (emit, output, recog); codes, opinit and
peep remain identical. Exact new hashes are in the recheck ledger.

## Boundary

Candidate: HOME/tmp/gcc-packed-split-v200.r7JJNpjJ/prefix-v200b.
Manifest: pdp10-testkit/manifests/PDP6-GCC-PACKED-SPLIT-FINAL-20261206-V200B.json.
SHA256: 252e090339ae387c61de1eae13a7601404754a524688d0e5a4fb27f196c8f31f.

Natural late split and derived-address producer reachability remain
unproven. Direct symbolic selector normalization was reviewed but
not separately exercised by the injection grid. Exact price joining
for the explicit slices, remaining scalar metadata, other pair
layouts (including mixed-stride SCmode), dynamic volatile bus-level
qualification and G2/G5-G7 remain open. No RAM/speed claim, production
install, commit or full cross-CPU sweep. DAS size deferred.
source_complete=false, deployment_ready=false.
