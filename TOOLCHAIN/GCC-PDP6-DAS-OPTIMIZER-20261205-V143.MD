# GCC PDP-6 G3a: host DAS optimizer repair (v143)

## Source findings and repairs

The compiler baseline is v142d; its source and all 20 runtime archives
remain unchanged. Host DAS baseline c48ba8edc7f6c133ffa50587a97f9dec2c326341.

The immediate-value optimizer used parsed magnitude without applying the
unary sign. The normal encoder already interpreted the complete expression
and masked its Y field. The shared optimizer now performs that same
18-bit sign/mask conversion before value propagation, immediate folding,
non-skipping test elimination and redundant mask decisions. Signed shift
counts continue to use their separate signed-count helper. Positive
immediate operands outside the halfword are also normalized exactly as in
the instruction encoder.

Opaque emitted data can be executable on a PDP-6. A raw SKIPA or XCT
previously did not seed the next-word skip guard. The two passes now
conservatively protect successors of raw data directives and bare numeric
or symbolic data words, retaining pending guards across zero-width
directives. Standard I/O instructions also conservatively protect their
successor (BLKI, BLKO, CONSZ, CONSO may skip). This does not establish
arbitrary raw-word branch-target or self-modifying-code equivalence.

Exactly three host optimizer functions change: opt_ac_integer,
opt_instruction_may_skip, opt_begin_line. Native DAS omits the optimizer;
no native implementation or memory budget is changed.

## Qualification

The 23-result assembly fixture executes on both AAP and SIMH. Five modes
each for the old and new assemblers: plain DXR, folded file DXR, folded
pipe DXR, plain DOBJ linked by DLINK, and folded DOBJ linked by DLINK.
All 230 candidate result comparisons pass. Old plain modes pass; each
of the three old folded modes on each model yields the same 18 expected
wrong results (108 total). File and pipe output agree byte-for-byte.
For the direct DXR V1 path, an independent RH18 relocation replay is
compared word-for-word with DXRCONVERT deposits, then transported as
fixed DXR V2 to the AAP batch loader. The DOBJ path executes actual
DLINK output. I/O guard tests inspect encoding, not device execution.

Plain image: 140 words; correct folded image: 131 words; old defective
folded image: 118 words. Nine safe resident image words are saved.
No timing claim is made. Standard GCC -c uses no -F: 72 adjacent C
cells (base/pdp6, native71/raw72, O0/O2/Os) produce byte-identical DOBJ
objects, with actual driver assembler selection checked. All four
libgcc and sixteen optional archives retain v142d hashes.

Existing fast and full DAS suites, bounded-store streaming, DOBJ/DARC/
DLINK integration, six phase naming/transport cases, seven relative
layout cases, 53 DOBJ1 consumer checks and the SIXBIT/optimizer suite
pass. The latter initially exposed a stale zero-store oracle: both
old and new assemblers correctly retain all 11 words when an unknown
indexed current-location span protects the whole unit. The oracle
now checks that guard; the separate zero-store-fault fixture retains
the positive SETZB fold requirement. No optimizer barrier was weakened.
The inventory and script ownership audits pass.

## Source inventory and scope

48 optimizer helper functions, 22 rewrite families, pass 1/pass 2
decision sequences and mode-specific literal and store-forwarding
paths are enumerated, with source hashes. Two independent inventory/
object replay runs produce byte-identical ledgers. This is a bounded
G3a repair and inventory, not an exhaustive operand-domain proof.
Strict-base opcode/alias acceptance and encoding, raw data versus
instruction context, relocation arithmetic, linker transformations,
archive extraction and complete semantic/price closure remain G3b/G3c
and G4-G7 work. No production installation or commit; physical hardware
and later-CPU execution remain unqualified.

Evidence: HOME/tmp/gcc-task-g3-das-v143.MSDA7f52.
Manifests in pdp10-testkit/manifests:
PDP6-GCC-DAS-OPTIMIZER-REPLAY-20261205-V143.json
PDP6-GCC-DAS-OPTIMIZER-INVENTORY-20261205-V143.json

DAS source SHA256:
d5abe4a5e3c7197877face6f0d408dd386c7a3848c5d1e80bdf8fb14b5bf81c2
DAS SHA256:
c1f3937e445c81047829e58e9b0c07b8b57176c24dbb17244f3632d11ad7e298
DAS2 SHA256:
8b930260318843e59e4f1ebcb25248aee953e34bddc409dd22df3473ef093f0a
Inventory SHA256:
4943c3c530135d7720d809ac6cb1529e423eead4db8dda1b0bc494133e6c2a48

source_complete=false, deployment_ready=false.
