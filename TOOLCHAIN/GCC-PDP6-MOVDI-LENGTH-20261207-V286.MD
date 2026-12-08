# PDP-6 GCC doubleword move length v286

The pre-KI movdi length now uses the same template selector as
pdp10_output_movdi. Preserve register overlap ordering, REG_UNUSED
partial-pair optimization, volatile source accesses and the native-71
negative immediate sequences. Count one inline word per template line,
without emitting instructions or formatting constants in the length
query. The later CPU DMOVE length attributes are unchanged.

Validation: 816 recognized synthetic cases per compiler, four
base/native PDP-6 ABI71/72 profiles, all seven alternatives, tied and
overlapping register pairs, memory loads/stores, volatile accesses and
all unused-word masks for register destinations. Exact sequence
identity and candidate lengths. All 68 original natural cells and 136
fresh AAP/SIMH outcomes pass, all 68 object files identical, text
total 53505 words unchanged. The 24 trace cells show 12492 calls,
14 residual overestimates (all code 30), no underestimates and no late
extension elisions. All six observed movdi differences are resolved.

Code 30 requires independent selection/length reconciliation: the
static packed scalar fragment crossing a word boundary emits four
words, while ordinary direct extraction can emit one. Do not blindly
reduce its old two-word attribute or use the new length to select the
old fallback printer path.

No full producer/cost rebind or G2/G5 closure; no installation or
commit. Two manual testkit tests registered. The pre-existing ownership
audit reports 36 unrelated issues.

Private work: HOME/tmp/gcc-pdp6-movdi-length-v286.NXyZo76z.
Manifest: PDP6-GCC-MOVDI-LENGTH-20261207-V286.json.
SHA256 02f902b91de9e75fca823e13e30a01b03190d5c7243d083b09ee4188a057e1d0.
