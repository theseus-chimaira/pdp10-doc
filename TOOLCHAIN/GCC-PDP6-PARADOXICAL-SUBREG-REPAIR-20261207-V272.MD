## 2026-12-07: PDP-6 GCC bounded paradoxical SUBREG repair v272

Extend expmed shared field normalizer through widening integer
SUBREGs only when the entire selected field is in the defined
low bits. Reject padding-overlapping requests from normalization.
Old HI->SI/DI->QI injected read/sign/write cells: 24 ICEs, all
started cells completed as far as compilation allowed. Fix
simplify_subreg's byte-zero round-trip shortcut: a narrowing
highpart followed by widening cannot recover the original value.
Let existing offset arithmetic determine legal composition.
Old 88 shape cases / 24 wrong folds (six highpart forms x four
profiles); final all 88 pass. Separate O2 fold execution check
on frozen old and new builds: four old wrong-result cells on
both models, four new passing. Only original narrow defined
bits compared; when simplifier declines, reference executes
original narrow view, not a substitute compiler implementation.
All 24 repaired expmed cells and four fold-execution cells pass:
216 injections, 2592 positive result checks. All 112 natural C
images identical to v271; reuse exact prior guest outcomes.
Final slice 56 fresh and 224 retained model outcomes.
625 compiled rows unchanged; only expmed.o and simplify-rtx.o
changed among 170 objects. Retain 64 prior target profile states.
Two final audits identical; 18 manifests, 5 manual tools.
No full historical restart, installation or commit.
v261 remains last integrated qualified compiler; v272 bounded
candidate. Natural reachability of failing injected RTL remains
unproven. No proof for accesses to unspecified paradoxical
padding, arbitrary paradoxical memory views, or other targets.
Next: remaining reload/final cleanup and actual volatile/indexed
field access preservation, then dependency-scoped historical
producer/cost rebind. Do not restart completed matrices unless
their dependencies changed.
Manifest: pdp10-testkit/manifests/PDP6-GCC-PARADOXICAL-BOUNDED-20261207-V272.json.
SHA256: ed7cd7493fc85256be84ca4219750da3cc5205b701ff52dd11ff3b5cbc404c3b.
source_complete=false, deployment_ready=false.

### Mechanism and limits

A paradoxical SUBREG defines the low bits corresponding to its
original mode; extra bits are unspecified. The shared expmed
helper now subtracts the leading padding of an aligned widening
view only if the requested interval lies within the defined
original low bits. It validates bounds after every chain step.
Nonparadoxical views retain their previous offset arithmetic;
other roots remain unchanged. HI roots retain their existing
right justification. No new temporary or instruction pattern
is needed for this normalization.

The generic simplify_subreg round-trip shortcut incorrectly
returned the underlying register when the outer and root modes
matched and both byte offsets were zero. On this big-endian
target, byte zero of a narrowing view can select a high field,
so that widening it has different defined low bits. Removing
the shortcut lets the existing offset arithmetic accept valid
lowpart round trips and refuse unsupported highpart composition.
The 88 shape checks compare actual returned RTL and root
identity. A separate six-case execution fixture checks SI->QI,
SI->HI and HI->QI round trips at high and low offsets. Accepted
folds are evaluated via the defined narrow result; refused
folds execute the original narrow view as an independent
reference. All three high folds are refused by the repaired
compiler; all three lowpart folds remain accepted. Both models
reproduce baseline fail_id 3 in all four O2 cells.

The expmed matrix exercises HI->SI/DI paradoxical views and QI
fields entirely within the original HI value, at both defined
byte positions, two field width/position pairs (3 and 5 bits),
unsigned and signed extraction and insertion. Six input pairs
per case, all four target/ABI profiles at O0/O2. Baseline
read/sign ICEs occur in operand_subword_force; baseline write
ICEs occur in simplify_subreg. Failed compilation cells are
not counted as executed individual cases. Final all 24 pass.
The additional four O2 fold cells pass all six cases each.
Natural C evidence is reused after exact image comparison.

The audit checks old failure artifacts, actual fold decisions,
compiler/source/tool/archive identities, linked images and both
models' logs. Only the two changed compiler object files differ.
No separate claim about arithmetic 71-bit semantics, unspecified
padding, paradoxical memory operations, other GCC targets, or
full source closure. Remaining dependency-scoped rebind is open.

Private work: HOME/tmp/gcc-paradoxical-v272.CBlt1fO7.
Compiler SHA256: 335d5f99d485aae3ed60434d69b4d43ccc140bd074d058cf41a47ab2a0dc219c.
