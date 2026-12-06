# PDP-6 GCC composed costs and price-hook review (F8.3, v117)

2026-12-04. F8.3 and F8 complete within the bounded Type 166 cost
policy. F9 and Task G remain open. No production compiler or archive
changes beyond v114 were needed. The cost adapter prices ordinary
speed expressions, not whole-program RAM or universal timing bounds.
Resident words, stack observations and execution model ticks are kept
separate. No physical hardware timing claim.

## Composed programs

New pdp10-testkit test-gcc-pdp6-composed-cost-v115.py builds three
workloads from separately compiled translation units, links actual
static archives, independently replays DOBJ/DARC/DXR and checks exact
results on AAP and SIMH using identical linked images. The mixed
workload reuses a deterministic 16-row subset of v93 with ten
intermediate observations per row. The conversion workload truncates
two unsigned DF measurements and one signed correction per row;
16 directed rational rows include negative fractions truncating to
zero, the upper unsigned half, maximum magnitude and signed endpoints.
The combined program executes both workloads. Compare v110 and v114,
base and PDP6, native71 and raw72, O0/O1/O2/Os. 96 real links, 192/192
guest executions pass. The model histograms reconcile, symbol maps
and relocated images match independent replay. Each distinct archive
member is counted once per link, not once per reference.

The startup reserves 128 initialized sentinel words on the stack.
Report non-stack TEXT/DATA/BSS separately from reserved stack and
highest changed sentinel. The latter is a lower bound on words written;
no proof of a minimum safe reserved stack or absolute maximum is made.
Code/data counts include the exact-result test harness and literals.

Representative native71 O2 current v114 results:

| Workload | Runtime | TEXT | DATA (excluding stack) | BSS | Observed stack | AAP ticks |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Mixed | base | 1702 | 0 | 30 | 63 | 280767397 |
| Mixed | PDP6 | 1194 | 0 | 30 | 33 | 99281859 |
| Conversion | base | 287 | 0 | 11 | 15 | 16909986 |
| Conversion | PDP6 | 287 | 0 | 11 | 15 | 16909986 |
| Combined | base | 1986 | 0 | 39 | 64 | 297643352 |
| Combined | PDP6 | 1478 | 0 | 39 | 34 | 116172066 |

All 24 current native/base pairs have no greater native TEXT or model
ticks. Native combined O2 saves 508 TEXT words and has 2.56x modeled
speed. This is the aggregate effect of F5/F6 static arithmetic, not a
new gain from optimizer price changes in F8.3.

The v114/v110 comparison separates the F8.2 unsigned DF cast change
from the already selected arithmetic implementation:

| Workload | Native TEXT saved | Base TEXT saved | Native observed stack saved | Base observed stack saved |
| --- | ---: | ---: | ---: | ---: |
| Mixed | 0 | 0 | 0 | 0 |
| Conversion | 176 | 371 | 6 | 18 |
| Combined | 29 | 29 | 0 | 0 |

These savings hold in each ABI/optimization cell. Conversion-only
modeled speed ratios v110/v114 range 1.446..1.634 native and
1.841..2.195 base; combined 1.069..1.093 native, 1.059..1.067 base.
Mixed image costs unchanged. Combined already extracts the relevant
arithmetic routines, so only 29 redundant words disappear. No increase
in resident code from F8 pricing alone was observed. Preserve the
existing size-mode policy: per-call instruction, literal, address and
copy costs are local; whole archive closures are one-time linked RAM
costs; stack is a separate observation. Do not charge a complete
archive body for every call site or introduce new runtime dispatch.

## Natural and synthetic cost-hook checks

New test-gcc-pdp6-floating-price-hooks-v116.py traces an ordinary
unmodified debug-symbol cc1 with GDB function entry and return
breakpoints. It separately builds synthetic RTL probes in the real
initialized compiler. Synthetic tests validate bounds and costs; only
the ordinary compilations establish natural reachability. 16 natural
traces and 384 synthetic price/fallback checks pass, both integer
ABIs: native O0/O1/O2/Os, portable O2/Os tuned166, KA10 tuned166 and
native tunedKA10. 474 successful price evaluations in total, including
existing comparison costs. At O2 both active architecture selections
naturally reach all five DF arithmetic operations and unsigned QI/HI
conversion to SF/DF, plus SF widening from register and memory and
SF comparisons. Actual returned native/portable prices differ as
expected, e.g. DF DIV register operands 825061 vs 9208448 nominal
ticks including conservative register copies. O0 has no natural
positive evaluations in this source; synthetic hook checks still
validate the active price policy. Os and incompatible processor/tune
profiles do not enter these speed helpers. Unsupported conversion,
volatile and unaligned memory, wrong RTL context, and early-lowered
calls retain fallback. This does not claim every legal address form
appears naturally. First synthetic fixture had a debugger variable
name colliding with a host register and an alignment attribute
encoded as default; correct with unique convenience variables and
explicit 18-bit alignment. Natural traces were not target failures.

## Source-form inventory extension

New pdp10-testkit inventory-gcc-pdp6-floating-v117.py supplements the
historical PDP6-GCC-REACHABILITY-20261204-V11.json. It reuses the
existing lexical collector and historical direct-sample inventory;
records source hashes, reviewed floating patterns with line anchors,
emitted mnemonic spellings and conservative lexical operand shapes,
actual archive member extraction, actual numeric opcode histograms
and natural cost-hook traces as separate evidence channels.
PDP6-GCC-FLOAT-FORMS-20261204-V117.json regenerated byte-identically.
24 source hashes, 240 lexical source candidates, 158 generated assembly
files, 38 emitted mnemonic spellings, 85 executed numeric opcodes in
48 current composed runs. All 85 have historical direct sample evidence.
The lexical candidates include disabled/later-processor forms; source
spelling is not an assembled opcode and numeric syntax is not proof
of AC/core residence. A direct sample for an opcode does not establish
coverage of every operand/address class or assembler rewrite. The
supplement explicitly remains source_complete=false and
deployment_ready=false. Task G must perform the full current source
review and reconcile all remaining forms. Do not discard the V11
review or claim complete coverage merely from these samples.

## Evidence and scope

Private stage HOME/tmp/pdp6-task-f83-v115.JEsA97GV. Reuse v114 prefix
HOME/tmp/pdp6-task-f82-v111.rHmnhb9G/prefix-v114 and v110 comparison
prefix HOME/tmp/pdp6-task-f8-v109.gCqOkRJU/prefix-v110. No new cc1 or
libgcc build needed. Logs composed-v115.log, hooks-v117.log and
inventory-v117.log. Evidence directories in HOME/tmp:
- gcc-pdp6-composed-cost-v115.3hkd1777 (96 links, composed-v115.json)
- gcc-pdp6-floating-price-hooks-v116.4h5386tu (final hooks-v116.json)
- gcc-pdp6-floating-price-hooks-v116.3ht39x5w (first synthetic harness defect)

Permanent supplement pdp10-testkit/manifests/PDP6-GCC-FLOAT-FORMS-20261204-V117.json
SHA256 505ba3936c96e7f314b574182ee5b26f32b41e5eafe573f07a1e95fd7709a8dd.
Three new testkit tools registered; inventory 760 scripts, 2700 matrix
sources, 614 special entries, zero audit issues. No new full later-CPU
execution sweep. F8 closed for measured finite domains; F9 fresh
private build and focused acceptance, then Task G complete source-form
review. No production installation, commits or pushes.
