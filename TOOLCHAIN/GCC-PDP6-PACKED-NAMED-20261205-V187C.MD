# GCC PDP-6 named packed scalar lowering (G5a3d5d, v187c)

## Reproduction and repair

The v186 synthetic AC0-source collision motivated a different
natural producer probe: a named volatile continuous packed record
and a by-value packed record parameter with a memory home.
The new unchanged gcc-pdp6-packed-named-v187.c exercises
9, 18 and 27-bit leading fields, an unaligned 36-bit word,
neighboring fields and nine boundary word values.

The v185a compiler reaches the late pdp10_output_movsi
alternative-10 split-store path. In the first global case,
constant zero assignment becomes SETZM of the containing word
and destroys its leading field. A subsequent read also uses
an incorrect coordinate (g_1 rather than g_1+1 for the tail).
Both PDP-6 models report fail_id 013 octal at O0/O2/Os.
These are natural C correctness failures, not evidence that
the nested-memory AC0 collision itself is naturally reachable.

The initial v187a correction admits named volatile continuous
records with constant scalar positions to pdp10_packed_access_ref.
It passes the global and local checks, then fails the by-value
parameter check (fail_id 015 octal). Parameter reads originally
used consecutive C storage-unit offsets as word displacements.
The final v187c additionally admits memory-resident continuous
PARM_DECL roots with a constant coordinate and width at most
36 bits. Register aggregates, pair fields, dynamic subscript
paths and extended target paths are not newly admitted.

Both repairs are in expr.c. Use the existing physical slice
load/store expansion before allocation. Propagate volatility to
fresh MEM copies; the assignment result is the stored value,
not a new volatile read. The candidate uses normal allocated
registers for its split fragments. No late scratch workaround,
new runtime helper, new ABI or MD/assembler change.

## Qualification

316 candidate exact independent image/map links (284 previous
caller configurations plus 32 new), 632 AAP/SIMH runs PASS.
All 284 previous assembly hashes unchanged. Two new sources
exercise both ABIs and base/PDP-6 at O0/O1/O2/Os.
Separate six old/intermediate control links and 12 guest
executions reproduce the expected failure markers.
In the three focused old compiler traces, 54 actual late split
calls include 27 AC0-source stores. Intermediate v187a has 18
late split calls and nine AC0-source stores. The 32 final new
fixture traces contain 1212 field output calls, none from the
late split helper. Normal and traced assembly agree.
The new volatile-result fixture also checks signed seven-bit,
unsigned eight-bit and full-word assignments. Across 16
profiles, all 48 assignment functions have exactly the expected
two/one/one DPB accesses, with no destination reread.

All 20 archives and all 263 member instances source-rebuilt
byte-identically, 72 G3 compiler objects recompiled identically.
Actual MD inventory retains 568 definitions, 563 generated rows,
64 profile states and six unchanged generated tables. Two
retained-evidence audits reproduce the semantic/rebase reports.

Natural nested split-store AC0 interference and derived address
reachability still need qualification; the original synthetic
collision is not globally repaired by this bounded producer
correction. Other metadata/fallback, pair operands, alias and
exceptional RTL, G2/G5-G7 open. No full cross-CPU sweep,
measured RAM/speed claim, production installation or commit.
DAS size deferred.
source_complete=false, deployment_ready=false.

Private candidate: HOME/tmp/gcc-task-g5-split-v187.2h2wI2TG/prefix-v187c.
Evidence: HOME/tmp/gcc-task-g5-split-v187.2h2wI2TG.
Original source saved as before-v187-expr.c.
Final manifest: PDP6-GCC-PACKED-NAMED-FINAL-20261205-V187C.json.
SHA256: 89168a42a186555c5145110fcddbc90fc8de57336bf5bf7928c923deae16e390.
