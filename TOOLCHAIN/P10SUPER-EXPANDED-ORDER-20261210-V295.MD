# P10SUPER expanded ordering research V295

## Scope and method

V287 minimal DSH exact31 input objects/13 generated C sources; KCORE
excluded. Extend V292 research domains, not production transformation
admission. Register domain includes direct AC MOVE/halfword loads,
SETZ/SETO, immediate logical operations, direct indexed/relocated
MOVEI/MOVSI. Track index and register RAW/WAR/WAW dependencies and
relocation identity. Stack domain adds direct nonrelocated SP reads;
read domain adds direct relocated memory reads. These latter domains
assume ordinary valid memory and are not qualified for faults,
volatile, async observation or all flag effects. No memory writes
moved. Source-marker exact object binding and consecutive source/word
locations required; split at labels/entries. Additional tail variant
admits explicitly bound ordinary direct JRST/POPJ predecessors rather
than freezing first candidate after those terminators. No CALL or
unknown predecessor admission. All projections are unlinked DOBJ
research copies, not a legality checker, new verifier or optimizer.

## Results

| Domain | Candidate instructions | Initial regions | Tail regions | Tail region words |
|---|---:|---:|---:|---:|
| Register | 2868 | 171 | 287 | 663 |
| Stack | 3142 | 227 | 367 | 871 |
| Direct read | 3194 | 234 | 376 | 894 |

Widest domain111 relocated/278 indexed instructions. In tail variant,
ascending destination AC changes85 regions/208 positions, descending
294/625, opcode102/238. Nine ordinary and nine tail projections all
produce21 FOLD rows/45 planned words, same as V287. No linked gain.
Final consolidated scripts and extracted V292 DOBJ reader reproduce
widest projection byte-identically independently. Existing DAS full
marker binding changes interactive fold behavior; fallback markers
again retain exact objects. No arbitrary memory/flag proof inferred.

Positive control uses two isolated unnamed tails in separate objects:
MOVE 2,4 / MOVE 3,5 / POPJ 17, versus reversed independent moves.
Ordinary plan empty; canonical fixture plan removes3 words from one
copy without extra JRST. The mathematical direct AC commutation is
bounded by the existing movement semantics; no native equivalence
claim for the wider census. This demonstrates that p10fold responds
to the proposed order, but not that DSH has additional such tails.
Prefer longer qualified fold-eligible sequences over more blind sorts.

V294 with the two stripped DSH helper objects excluded from p10fold
input produces19 FOLD rows/41 words, rather than21/45; DLINK emits
byte-identical DXR. No extra gain. Retune experiment increases reserve
785->787 in V287 source and repeats the V294 closed-source pipeline.
Ordinary build without optimizer initial13313; after two qualified
rewrites image11271/BSS1000/initial13311. V276 model PASS and two
native independent pressure suites20 CLEAN: BRK14334,dynamic1022,
VM14336,SP13020,879 returns/138 allocs unchanged. Reserve increase
not sufficient to alter this peak allocation pattern. GCC/DAS/DLINK/
p10fold hashes unchanged. Do not select standalone reserve-only
source: would cross the initial page boundary without optimizer.
No new tools, production DSH or KCORE changes, no install. V287 source
reference and V294 experiment retained;2046 raw words to12KW.

Testkit032490f, tests/experiments/daimos-p10super-binding-20261210-v295.py
(DAIMOS_TREE USERLAND_BUILD NEW_WORK [tail]), order-census counterpart
(WORK register|stack|read [tail]), extracted daimos_p10super_dobj_v295.py,
and daimos-p10super-order-control-20261210-v295.sh. Use p10fold -m 2
-P plan with each projection objects.list for reports only. Evidence
HOME/tmp/p10super-dsh-order-20261210-v295.RnVZjv; widest independent
reproduction p10super-v295-repro.dMHbi1.
