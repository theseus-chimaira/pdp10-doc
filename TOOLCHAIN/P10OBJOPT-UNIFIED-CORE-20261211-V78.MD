# P10OBJOPT unified core V78

2026-12-11. User approves the OS-independent P10OBJOPT name and
combination of P10SUPER/P10FOLD. Experimental standalone host build
under daimos-tools/research/p10super-p10fold-20261211-v78/.
Preserve qualified V49 super and V76b fold algorithms; DLINK V76b
remains a separate consumer. No DAIMOS-specific logic in optimizer.

## Implementation

Separate super and fold C modules share p10objopt-input-v78.c/.h,
immutable DOBJ object representation and halfword relocation indexing.
Reuse V49 range/branch and V42/V76 shape functions unchanged. Keep
strict fold relocation admission and legacy super's first-record
index behavior distinct. Entry index allocated only when needed by
super; combined mode releases entry metadata before building groups.
Object ownership and cleanup shared at entry points. Existing analysis
algorithms retain their historical constraints and diagnostics on valid
input; error messages on failed reads may differ.

    p10objopt super [super options] object.dobj ...
    p10objopt fold [fold options] object.dobj ...
    p10objopt analyze -m 1 -P fold.plan object.dobj ...

Combined analyze is a single-domain sequential analysis of immutable
objects, not joint instruction/folding optimization; plan refers to
unmodified inputs. Existing cold-symbol policy and P10FOLD1 JRST
cross-domain support available through fold mode. No new admission,
verifier or automatic rewrite. Legacy basenames p10super/p10fold
select the corresponding module. Standalone Makefile creates a
versioned executable and three aliases within its OUT directory;
no default production build/install change.

## Qualification

Eight domains: V73 DSH, four V62 Libgcc multilibs, V60 DARC/DLINK/
OBJDUMP. 56 comparisons: full super, peephole, guarded, branch,
fold min1/min2 and combined min1. stdout/stderr and generated plans
match separate V49/V76b invocations byte-for-byte on valid inputs.
C99 -Wall -Wextra -Werror build and rebuild; executable file bytes
not identical across build command paths, alias behavior identical.
V1277 fields PASS; V36 span and V76 JRST native PDP-6/KA10 4/4 PASS,
fixed/relative/MRES structure and strip fallback PASS. First DSH
replay mistakenly used min2 plan from comparison loop; corrected to
min1 and V73 10277 image/933 BSS plus map byte-identical, DXRCHECK PASS.
No new full DSH guest execution. No new image reduction or measured
host memory/speed improvement; combined mode avoids repeated object
load/index construction. Exact V37 selection still Python; global
candidate scoring, literal-pool emission and further optimization
remain open. V77 measured VM peak 13312 remains unresolved.

Research DB dsh-functions-super-fold-v78.sqlite3, 56 comparisons,
303 hashed inputs, eleven checks, integrity ok. Existing testkit
V1277/V36/V76 tests reused, new comparison driver in testkit
 tests/experiments/daimos-p10objopt-compare-20261211-v78.py.
No installed tools changed, no git merge or production DSH changes.
