# Native KCC v64q: streaming static initializer layout

Compiler 5917710, parent 23371e4. DAIMOS-testkit 44823bc.

KGEN retains typed initializer traversal, constant classification,
symbol/literal ownership and runtime-expression generation. KOPT
owns the physical cursor, byte-prefix selection, aggregate member
positioning, alignment and zero padding. Resolved layout events
carry numeric offsets, widths and values; no second typed tree
is required. The consumer maintains a growable stack of layout
frames proportional to nesting, not array length, released at
module completion or malformed-input exit. Integrated KCC shares
the same layout consumer. Label differences use the consumer's
current bit cursor. Version 19 of KPCODED is required; KIR6 and
KPT are unchanged.

The producer's old locctr, bpos, bsiz, bpw and savlct state is gone.
Noncanonical serialized 18-bit chunks, invalid layout nesting and
invalid event operands are rejected.

| Phase | v64p | v64q | Delta |
| --- | ---: | ---: | ---: |
| KCC/KCPP | 34952 | 34952 | 0 |
| KPARSE | 60921 | 60921 | 0 |
| KGEN | 68152 | 67856 | -296 |
| KOPT | 30246 | 31020 | +774 |
| Total distinct images | 194271 | 194749 | +478 |

Image plus BSS in 36-bit words. KGEN needs another 6416 words
removed for the hard 61440-word limit or 10512 for 56K.
KPARSE has 519 words of headroom; KOPT has 30420 words.
The total footprint grows, but the largest phase shrinks.
The comparison corpus's intermediate streams grew from 55553634
to 55948954 host octets (+0.71%). Disk transport is secondary to
the maximum resident image. Dynamic RAM and speed are unmeasured.

Native links and 80 integrated/split compiler comparisons passed.
112 baseline/candidate assembly outputs were byte-identical,
including the initializer corpus and compiler source units.
The new nested initializer fixture passed on PDP-6 for both
versions and both optimization modes (four runs).
Seven malformed event tests and both incompatible-version
directions passed. Two existing flexible-array parser rejections
were retained. Full native execution under DAIMOS remains open.

Installed the matched development bootstrap into PDP10_PREFIX;
all five installed DXRs matched the staged files and passed
dxrcheck. Evidence HOME/tmp/kcc-initlayout-v64q.IJNJvV
(native-final.log, test-final.log, phase-final.log, stage.log,
local.tar.gz).
Archive SHA256:
ffcf05904499386e36a8aa44d9b0417a0be79e69644232e6cf9e471133d30a23.
Rollback HOME/tmp/kcc-bootstrap-before-v64q.4RTJBj/local.tar.gz.

Remaining initializer candidates include constant pointer
interpretation (gizptr), scalar classification, and aggregate
traversal. The layout transfer alone does not remove these.
The next larger opportunity should be selected with fresh
native function-size measurements; allocator-visible optimizations
must not be discarded merely to move their scheduling to KOPT.
