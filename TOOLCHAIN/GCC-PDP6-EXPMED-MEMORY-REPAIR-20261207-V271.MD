## 2026-12-07: PDP-6 GCC bounded memory extraction SUBREG repair v271

Extend the shared expmed view normalizer to nonparadoxical integer
SUBREG chains rooted at a constant SI ZERO_EXTRACT of an SI MEM.
Map only bounded views wholly within the right-justified extract's
defined value bits to the original word and physical bit position.
Old direct controls 24/24 pass; nested baseline 20 compiler ICE
cells plus four wrong-result cells on both models. All six started
O0/O2 matrices complete before compiler changes. Final 48/48
cells, 576 injections and 6912 positive checks pass. Both input
words and source values checked. All 24 direct control images
identical; their guest executions were repeated in the new
matrix. All 112 natural C cells exact image identity, prior
outcomes reused. Final slice 96 fresh and 224 retained model
outcomes. 625 compiled rows unchanged; only expmed.o changed
among 170 compiler objects. Retain 64 prior target profile states.
Two final audits identical after correcting a stale audit build
path; no simulator replay for audit correction. 20 manifests,
3 manual tools registered. No full historical restart,
installation or commit. v261 remains last integrated qualified
compiler; v271 bounded candidate. No natural C reachability proof
for the injected defects. Direct nonvolatile symbolic word memory
with canonical extraction views tested; arbitrary partial/padded
extractions, paradoxical chains, volatile/indexed access request
semantics, remaining reload/final consumers and historical
dependency-scoped rebind remain open.
Manifest: pdp10-testkit/manifests/PDP6-GCC-EXPMED-MEMORY-BOUNDED-20261207-V271.json.
SHA256: 8fcb8754b31ac121e4c34de2b7837d8f1ef4d1fe1e22c13166d2567bef99fb4a.
source_complete=false, deployment_ready=false.

### Mechanism and limits

The v270 helper walked bounded nonparadoxical integer views but
accepted only register roots. A nested QI view of a canonical HI
memory extraction could reach the generic expansion as a nested
ZERO_EXTRACT, which is not recognized. In optimized insertion
cells the generated result instead corrupted the selected field.
All 20 failed compiler cells stopped at their first injected
function; they are not counted as complete injection executions.

The shared helper now recognizes a constant, in-range SI
ZERO_EXTRACT of an SI MEM after walking the SUBREG chain. It
subtracts the leading zero padding of the right-justified extract,
then adds the original extract position. Only requests entirely
within the defined extracted bits are normalized. The original
MEM is preserved, rather than constructing a new byte pointer.
Register roots follow the unchanged v270 branch. The caller
recomputes bitnum, bitpos and offset for the physical root.
No new pseudo, stack slot or machine pattern is introduced by
this normalization.

The baseline and final test grids separate direct canonical QI
views from nested QI views of canonical HI extractions. Four
physical byte positions, three relative width/position pairs
(3, 5, and 9 bits), unsigned and signed reads and register writes,
six distinct input pairs, four target/ABI profiles at O0/O2.
The actual simplify_subreg produces the initial memory view;
the nested view is injected into the real expmed functions.
All original and repaired guest evidence is independently
checked on both models. The direct final controls have identical
images to their baseline, but were executed as part of the
already-started final matrix. The 112 natural C cells were
recompiled and their exact prior images reused.

The final audit reconstructs images, validates original ICE
diagnostic artifacts, both models' logs, tool/archive hashes,
source changes and compiled table identity. A stale build path
in the first audit was corrected without changing the compiler
or restarting guest tests. The 64 target profile states retain
their earlier dependency-bound evidence. The test scope does
not prove arbitrary padding-overlapping or paradoxical views,
all volatile/indexed memory traffic, natural reachability of
the specific nested RTL, or full source closure.

Private work: HOME/tmp/gcc-expmed-memory-v271.syw3nQox.
Compiler SHA256: 181e7e382bfd9d757a4b1090350d2801b3f8526a1830b2aba1a5784fffa3e4f2.
