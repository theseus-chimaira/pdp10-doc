# PDP-6 GCC static/source rebind v295

Candidate compiler unchanged v287. Reconcile all 384 historical v261
static paths against the current regenerated MD inventory. 382 exact
definition/constraint identities, two reviewed successors, 66 additional
paths from the v265/v266 repairs; 450 current static paths. Historical
evidence hashes are checked, not assumed to be current semantic proof.
Three negative controls reject missing/duplicate paths and changed hashes.

All 508 original v279 source obligations map to the current inventory:
121 dynamic roots, 283 semantic groups, 104 lowering roots. 492 exact
definition identities, 12 changed definitions, four reviewed successor
mappings. Preserve every original obligation; mapping is not closure.

Replay all 64 bounded historical printer/recognition profiles against
the v279/v280 baseline: 37952 cases, all exact, 58 bit-identical objects.
Six recognition/constraint-only profiles have no object. The initial
audit incorrectly handled negative recognizer codes and XOR markers;
retry all eight affected constraint/XOR profiles, all exact. The initial
process recorded the script hash at exit after the file was changed for
the retry. Preserve its actual loaded script snapshot and the retry
snapshot separately; bind both to the consolidated audit. The installed
audit now captures and verifies the script identity at startup and exit.

Fresh v265/v266 focused SUBREG runs: 1504 accepted printer cases,
138 guest groups, 276 AAP/SIMH runs including eight intentional negative
outcomes; 10528 positive model checks. All 66 added static paths and
both repaired successors observed. Verify guest artifacts and sequence
hashes. No new compiler defect.

Join current strict observations, focused cases and all 924 hash-bound
natural annotated outputs. No unresolved natural annotation names.
433 distinct observed nonempty paths out of 445; 12 nonempty paths
still need targeted historical evidence rebind. Five source dispositions
(zero-output/split-only) retained separately. The pending groups are
ADJBP (four paths), DIV literal (one), carry (five), scalar width
guards (two). This is an observation ledger, not closure of all
semantic, ordered-memory, timing or producer contexts.

Three manual audits registered. Existing 36 script ownership issues
remain. No source changes, installation or commit; v261 last integrated.
Next finish the twelve targeted static paths; then remaining dynamic,
lowering, semantic and runtime/FP/hook/cost obligations. G2/G5-G7 remain
open. No KA10 work.

Private work: HOME/tmp/gcc-pdp6-strict-rebind-v295.fCwzn44K.
Manifest: PDP6-GCC-STATIC-SOURCE-REBIND-20261207-V295.json.
SHA256 c1080c0d9f03018dd574a0b00b0712116c675186375f32a66edfc0e94a0bda3b.
source_complete=false, deployment_ready=false.
