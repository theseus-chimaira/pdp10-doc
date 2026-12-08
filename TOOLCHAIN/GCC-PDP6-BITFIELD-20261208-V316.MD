# GCC PDP-6 unsigned bitfield coverage v316

Continue the original v300 dynamic coverage queue on unchanged
private v301. Exercise codes 89, 93, 94, 95, 96, 97 (unsigned
extraction) and 101 through 105 (insertion). Four base/PDP-6
native71/raw72 profiles, 258 rows each; all 1032 recognize and
print. Use independent 36-bit field masks and result oracles,
tied/disjoint accumulators, direct symbol memory, and preservation
of all other accumulators, SP and neighboring memory. QI field
domains are bounded; code94 uses its explicit 16-bit sequence.

508 positive and 22 intended negative guest groups pass on both
AAP and SIMH: 1060 successful outcomes and 8128 positive
vector/model checks. Eight additional groups fail on both
models at vector 2. Code101 with tied AC1 source/destination,
field position zero and width 1/9/16/32 emits LSH instead of
a preserving insertion. The shared output_bitfield_move shift
selection uses zero_extended_p(reg,0), which is trivially true
even without a prior definition. A right shift does not implement
the RTL partial update. Six natural C union/bitfield control
translations assemble, but do not reach *insv_reg; natural
reachability is open. Bind all isolated failure artifacts and
retain the defect for the combined repair phase.

180 conservative default-length overestimates (144 code89,
16 code93, 16 code94, four code101 full-width tied zero-output);
no underestimates. Not a finalized branch length measurement.
No timing or ordered request closure. Ten original dynamic
obligations receive bounded PASS; code101 remains failed.
Dynamic ledger 55 PASS, four failed/suspect, 62 remaining.

Two initial harness defects corrected: initialize detached INSN
predecessor/successor links; use ZERO_EXTRACT:SI over MEM:BLK
rather than ZERO_EXTRACT:BLK. Neither initial rejection nor
detached-chain crash is a target failure. Delete 7834 files
from superseded runs. One manual audit registered. Ownership
audit still reports 36 issues across 18 distinct scripts.

User requires all confirmed target defects to be repaired
together after remaining coverage; resolve all ownership issues
in the same concluding phase. Do not mask failures or merely
register obsolete scripts: remove superseded scripts when no
longer referenced, reconcile real delegated or manual owners,
and require zero ownership audit issues. No target repair,
installation, commit or KA10 work in this block.

Manifest PDP6-GCC-BITFIELD-20261208-V316.json.
SHA256 289f03774531474860003920ec43a8d5b78411e169ca26df4f8fb7fde3ab7de7.
source_complete=false, deployment_ready=false.
