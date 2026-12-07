# PDP-6 GCC indexed AC0 and sign-store correction (v236)

## Reproduced compiler defect

The Type 166 index field zero means no index read. Six static MD
patterns allowed the general register class r for an operand printed
as an index. Explicit hard register AC0 is possible despite ordinary
allocation fixing it. Real C using a local asm register and an empty
read/write asm reproduces *XORI_reg, *XORI_const_plus_reg,
*MOVNI_reg, *MOVNI_const_plus_reg and *TLC_reg. Old DAS assembles
(0) as X=0, giving a wrong result on both PDP-6 models. E.g.
XORI 1,(0) encodes 431040000000, not a read of AC0.

Change each index operand constraint to x. Reload now copies the
explicit AC0 value into a valid index register; nonzero index use
remains legal. Apply the same architectural constraint to
*casesi_tablejump, which has no natural AC0 failure reproducer in
this work. This is a source constraint correction, not an assembler
or emulator workaround. The encoding rule also applies on later CPUs.

## Additional predicate defect

*sstorehi has memory_operand with register constraint r, but HRREM
requires a register source. The sibling *zstorehi already uses
register_operand. Actual old recognizer returns -1 for register and
82 for memory; the new recognizer returns 82 for register and -1
for memory. This fixes the inconsistent recognition/constraint
contract, not a separately reproduced natural C wrong result.
Eight recognizer configurations and twelve actual HRREM printer
words; 504 exact result/PC/timing intervals, repeated samples exact.
Full AC state and memory checked by v231 word oracle. No flag claim.

## Regression and source identity

Private v236 cc1, SHA256 26cab6cc3386134ef470360aab98bd79569fe8d7b669530de10f70b75e3a82cc.
Five real C operations with explicit AC0 and AC5 controls, 12 source
values and two accumulator values. 16 candidate cells (base/PDP6,
71/72, O0/O1/O2/Os), 32 guest runs / 7680 checks. Each of five old
failures independently tested in all four base/PDP6 ABI profiles:
40 negative guest runs, all reject at the first incorrect result.
Four KA10/KI10 ABI O2 compile controls remove the same bad index.
Independent DOBJ/DXR replay and exact guest outcomes; no later CPU
guest claims. All 924 prior natural source cells recompiled exactly,
no changed assembly, no new broad guest replay. All 64 profile states
and 563 generated rows unchanged. Seven MD definitions changed (codes
82,192,193,268,269,270,387); only generated insn-output.c and
insn-recog.c differ. Other generated files and retained archives/tools
are byte-identical. Archives have not yet been rebuilt by v236.

The initial broad Boolean/halfword audit was interrupted by the
inconsistent sstorehi predicate and the AC0 defect. It is not accepted
as coverage for the 86 unwitnessed alternatives. Draft retained under
private work; no unregistered failed script left in the test tree.
The recognizer probe initially used unavailable gen_rtx macros, then
failed seed equality because recog_data was not restored. Use the
actual fmt constructors and save/restore the full recog_data struct.
A separate oracle typo used opcode 576 instead of 572 (HRREM);
corrected r3 reruns pass, all seed output bytes exact. Failed runs
are not accepted. No workaround in production code.

## Boundaries

Retained private V8 DAS and DSH snapshots, KCC shared binary drift
still separately recorded; isolated candidate prefix excludes KCC.
The 2254 observed-form and 42 synthetic count contexts are historical
v233 evidence pending the new compiler binding. Runtime rebuild,
FP/hook, injection, transaction, producer and form rebind remain.
No production install, commit or final source/deployment acceptance.

Permanent tests: tools/test-gcc-pdp6-index-ac0-v236.py,
tools/audit-gcc-pdp6-index-replay-v236.py,
tools/test-gcc-pdp6-sstorehi-v236.py (pdp10-testkit).
Private work: /home/theseus/tmp/gcc-logic-context-v236.m7pXLwUT. Prefix: prefix-v236.
Manifest: PDP6-GCC-INDEX-REPAIR-FINAL-20261206-V236.json.
SHA256: a93cc3f094656c5f7a46799eba19b54cc8712b00e2721dc023e2fef0f0315f6b.
source_complete=false, deployment_ready=false.
