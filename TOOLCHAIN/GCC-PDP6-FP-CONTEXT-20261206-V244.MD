# PDP-6 GCC rounded floating arithmetic contexts (v244)

Continue v243 with unchanged v240 cc1 and retained V8 DAS. Eighteen
previously unwitnessed single-word SF arithmetic alternatives, twelve
opcodes: FADR/FSBR/FMPR/FDVR AC, M and B destinations. Four base/PDP6
71/72-bit profiles, 660 actual generated printer cases each, 2640 total.
Register, direct/indexed memory and CONST_DOUBLE:SF literal operands,
matching constraints, actual ABI bit and selected operand predicates.
96 RH18 literal relocations, two distinct literal words per profile
(1.0 and 2.0), independently expected encoding and literal contents.
No DATA/BSS. No arbitrary floating constant or full RTL recognition
claim.

61632 isolated result/PC/timing intervals. Independent normalized
FP arithmetic and pulse model from v227/v232; AC and E destinations
checked separately, all fast registers and core operand checked,
including applicable aliases and unchanged adjacent AC. Normalization
entry state and timing checked. AC-result and memory/both writeback
schedules combined in a new C99 probe. Standalone predictor and actual
machine samples byte-identical. Selected nonzero normalized input
pairs with both signs and selected exponent/fraction differences;
no exceptional input/result or universal flag guarantee. Some indexed
physical combinations are excluded by installed-bank and alias limits;
all printer cases have at least one successful machine interval.

Two full runs, independently compiled probes and predictions,
actual printer words, objects, vectors and samples byte-identical.
Each run repeats actual machine samples; three negative sample checks.
Second run strengthens the F constraint check and binds the previous
FP proof manifests. Initial strengthened run rejected a mistyped
historical SHA256; corrected to the v227-bound fixed model hash.
No compiler or assembler repair, no new guest runs. The current live
DAS/DSH sources are not requalified; retained V8 host tools remain
bound. Existing 2262 observed forms remain separate from synthetic
static contexts.

301/377 nonempty static templates now witnessed; 76 unwitnessed.
All 283 prior semantic/RTL/operand/sequence review obligations remain,
including the v243 scalar SI upper-word and UNSPEC width questions.
121 dynamic and 104 lowering roots remain open. Next control/stack
and multiword templates, including floating comparisons/conversions.
No installation or commit.

Registered test: tools/audit-gcc-pdp6-fp-context-v244.py.
Private work: /home/theseus/tmp/gcc-fp-context-v244.0B5Tps5W.
Manifest: PDP6-GCC-FP-CONTEXT-FINAL-20261206-V244.json.
SHA256: a432e370bc13a66452382569008aeb4add24a5f46327cf6d8021465302758d33.
source_complete=false, deployment_ready=false.
