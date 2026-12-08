## 2026-12-07: PDP-6 GCC original G2 loadhi context review v274

Return to the original G2/G5 work queue; stop standalone exhaustive
SUBREG defect searches. Fix length attributes of *loadhi and
*zloadhi (codes 76/77). Local unsigned halfword load printer emits
18 inline instruction words for a register-held pointer, 20 for
a memory/stack-held pointer, 13 for a constant logical bit pointer,
and 1 for ordinary native constants. Length excludes literal pool
words and dynamic loop iterations. Baseline 576 strict length cases,
336 deviations; repaired 576/576, plus 96 indirect-slot/PRE_INC
length and printer cases. No printer body changes. All 2032
historical strict sequences from v263/v264 byte-identical (including
32 invalid historical zero-displacement stack cases excluded from
execution evidence). Retain 1432 prior model outcomes, including
160 intentional negative outcomes, by exact sequence/tool/image/
request evidence. 48 natural cells exact image identity; retain
96 model outcomes and 16 previous exact-image cost measurements.
1528 retained, zero new simulator executions. All 625 compiled
rows unchanged except anonymous MD source-line names; generated
attribute code changes only for 76/77. Prior 64 target profile
states retained. Final audit passed; 8 manifests, 5 tools.
No full historical restart, installation or commit.
Original v230 dynamic context queue: two bounded reviews recorded,
119 not yet reviewed (from 121). This is not a full closure count:
native I=1/fast-memory alias, ordered PRE_INC/indirect-slot access
requests, per-context timing and full producer rebind remain
explicitly open. Original semantic groups 197 unreviewed and
104 lowering roots pending. The 2 bounded reviews do not close
all their residual obligations. v261 remains last integrated
qualified compiler; v274 is a bounded candidate. Next continue
the signed HI load and store dynamic family, then remaining
original groups. No standalone SUBREG search; fix concrete
failures discovered in the original plan.
Manifest: pdp10-testkit/manifests/PDP6-GCC-LOADHI-LENGTH-BOUNDED-20261207-V274.json.
SHA256: 74538496f940aced7267cbc3343bcebe8d5f6f093fe651d6fb0599054bd6631b.
source_complete=false, deployment_ready=false.

### Mechanism and qualification limits

The default length of one instruction was not valid for the
unsigned dynamic halfword load printer. Add pdp10_loadhi_length,
a side-effect-free local-addressing classification of its output
paths, and use it in the two machine descriptions. No additional
target instruction, register, temporary stack slot or literal is
emitted. Extended-addressing behavior remains at its previous
length; the other CPUs are not qualified here. Signed load
patterns and stores are separate original roots.

The frozen v273 baseline and repaired v274 length matrices
inspect the actual strict recognizer, constrain_operands,
insn_default_length and output template. All 576 accepted
sequences are identical; 336 length values change to their
correct inline instruction word counts. The supplemental 96
strict cases establish the lengths of indirect pointer slots
and native PRE_INC (20 and 1 respectively). Those cases do
not independently qualify ordered memory accesses.

Reprint v263/v264 context, stack and constant matrices with
their original GDB inputs. All 2032 accepted sequences and
recognizer decisions are byte-identical. The previously
excluded 32 invalid stack forms do not enter execution proof.
The final audit checks the retained source, object, image,
map, simulator log and request log hashes. Prior finalized
audits already independently linked and decoded the evidence;
do not restart the simulator or replay the complete old audit.
All 48 selected natural C cells and all 16 v262 cost images
retain exact identity. Static length is not elapsed execution
time or total linked storage including literals.

The original v230 inventory is immutable. The new manifest
contains explicit current-code joins for original roots 76
and 77, with bounded review status and residual obligations.
119 of the original 121 ordinary dynamic context roots remain
not yet reviewed; this is not a claim that the two reviewed
roots are globally qualified or that other historical evidence
has been rebound. The original semantic and lowering queues
are unchanged. Continue the original work plan instead of
seeking arbitrary synthetic SUBREG combinations. The final
audit verifies source hashes, generated output/extract body
identity modulo source-line names, exact attribute table
delta and all 625 compiled rows. No production installation.

Private work: HOME/tmp/gcc-loadhi-length-v274.pyYDqRug.
Compiler SHA256: dfe7116b37860c394727d50fe5361406ae7dd358f953c8858519ddf8dc52daae.
