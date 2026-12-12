# P10SUPER guarded register sum V293

## Scope

V287 minimal DSH only. KCORE excluded. V292 found76 MOVE/ADDI
source pairs. At dsh_heap.dobj offsets000007 and000111 (octal),
source-bound CAIL lower/upper guard establishes nonnegative a in
[lo,hi). For positive increment k, hi-1+k <=0777777 implies the
36-bit sum equals zero-extended indexed18-bit EA; no new arithmetic
carry or overflow. The refused path skips the entire pair. Grow
retains disjoint MOVE AC13,AC1 / SUBI AC13,1. No general assumption
that arbitrary registers contain valid local addresses. Remaining74
sites require typed/range/liveness facts. No AOJA change.

## Policy regression before candidate implementation

Existing V210/V245 control/JFCL and V239 movement semantics support
the bounded context. Reuse existing AAP guest HALT acknowledgement;
installed AAP lacks aprflags, use actual JFCL observations instead.
Exact heap DOBJ words bound at guard and pair offsets. Test13 values
including zero, negative, 18-bit boundaries, high bits, signed extrema,
three seed arithmetic flag contexts, both guards, original/replacement.
Final test includes intervening MOVE/SUBI and checks its AC result.
78 paired cases each SIMH and AAP (156), refusal sentinel, result,
input AC, intermediate AC, OV/CRY0/CRY1 equal, at least3 distinct
flag observations on each model. Initial test omitted intervening
pair; only final test counted. No arbitrary-PC/interrupt/PC-change
flag proof, no full DSH reachability claim. No new verifier.

## Candidate implementation and limits

Tools branch experiment/p10super-v293-guarded-sum-20261210-v1,
38b10d8dc5a03b30a1f0888b6833d2de357bc7a1. Report-only C99 function
reuses V291 pair admission and existing relocation/entry checks.
Require direct bounded CAIL pair, local JRST refusal outside region,
known non-skipping predecessor, disjoint optional MOVE/SUBI, no
local interior entry or relocation in arithmetic words. Regression
2 positives/6 negatives (skip, interior label, wrap, mutation,
wrong AC, absent guard); V291 regression remains PASS. Exact V287
object set reports exactly two GUARDED-SUM-CANDIDATE lines, separate
from existing three unqualified incdec reports. No rewriting yet:
source/global entries, indirect code identity and asynchronous
observation contract must be checked before emission. No install.

## Fold-directed cold analysis

Existing p10fold -a cross-domain report, dsh_init donor and all other
DSH objects read-only anchors, -x original plan, startup allowlist
state_init/start_classify/start_prepare/start_apply. Two tail matches
with one added JRST, projected5 words (4+1). Source labels locate
static line/count-validation startup tails; p10fold enclosing exported
symbol attributes both to state_init, not exact static function.
Baseline plus all six V292 schedule/zero projections unchanged.
Cross-domain mode does not emit a plan, no linked or native gain.
Prioritize stronger fold eligibility/targeted ordering, not global
sorting or indiscriminate extra branches. User RAM-first priority
may justify cold JRST only after measured cost and full proof.

Testkit 0e54c74, tests/experiments/daimos-p10super-guarded-admission-
20261210-v293.sh and daimos-p10super-guarded-sum-policy-20261210-v293.py.
Regression environment PDP10_TESTKIT, SIMH_PDP6, AAP_PDP6; arguments
new work dir and exact V287 heap DOBJ. Evidence HOME/tmp/
p10super-dsh-guarded-20261210-v293.9Mshff. V287 VM14336 unchanged,
2046 raw BRK words remain to12KW.
