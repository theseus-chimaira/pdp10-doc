# PDP-6 GCC: residual instruction and ADJBP timing policies (V580)

V580 qualifies the seven V576 conditional timing forms and four V577
static loop contracts in the domains below. V570 remains installed;
compiler cost heuristics and AAP sources are unchanged. Timings are AAP
Type 166 IT0 intervals in ns, not new physical hardware calibration.

## DPB and SKIP

V578: 6042 DPB intervals (42 retained-vector reruns and 6000 new
operand cases) and 1344 SKIP intervals all agree with predictions.
V580 adds 999 DPB intervals covering carry lengths 0 through 36
(27 cases each), using actual residual destination ACs 1, 4 and 16
(octal), and inner index AC17. The deliberately constructed carry
chains resolve to fast AC0. The earlier sweep covers fast/core data
classes. This does not claim their entire Cartesian product.

The byte model uses the existing width/position and memory overlap
components, plus the full 36-bit inner-index carry delay. Scope:
valid local byte fields, direct literal pointer, no inner indirection,
private single core bank, fast ACs. Unknown runtime X retains the
existing compiler carry allowance, not an exact time.

SKIPL/SKIPGE: nonzero destination AC, direct core operand, initially
idle private banks, no interrupts. With two Type 161C modules, both
ordinary and interleaved, the isolated interval is 9435 ns when code
and operand select the same physical bank, 7685 ns otherwise.
The compiler need not assume a faster bank when placement is unknown.

## ADJBP sequence timing

V578 executed all four static minus-one/dynamic templates: 792
sequences, 49062 intervals. All result and PC oracles passed, but
isolated prices underestimated all 792 sequences. V579 accounts for
residual core occupancy across instruction boundaries. The same
49062 intervals and 128719 independent holdout intervals (1089
sequences) now agree exactly. No result or interval failure.
The holdout changes byte widths, positions, Y, counts, stack alignment,
stack LH and scratch values, using retained linked templates; AC
allocation remains AC3 destination, AC4 source, AC10 count (octal).

For an instruction with isolated price t_i and final core ready time
r_i, both relative to its effective IT0, initial idle bank state is
w_0=0. The recurrence is
    T=sum_i(t_i+w_i)
    w_(i+1)=max(0,r_i-t_i-250)
where 250 is nominal fetch ACK delay. r_i follows the existing read,
write, read/modify/write and fetch schedules, not fitted transition
deltas. The time recurrence needs one scalar; the separate operand
oracle executes the instruction sequence. This is not a constant-time
formula in the adjustment count. Scope: private single 16K core bank,
fast ACs, valid local fields, admitted literal/code/stack placements,
initially idle memory. No general interleaved ADJBP, interrupt,
arbitrary pointer-chain or whole-program timing claim.

## Compiler policy

Retain current GCC admission guards and heuristics for unknown
runtime count, P/S, carry and placement. No O(count) simulation in
the optimizer and no claim that its 100-instruction ADJBP expression
heuristic is a measured duration. Model qualification is complete
for these eleven enumerated residual form contracts, not the general
source/G5-G7 release gate. No compiler or assembler repair required.

Evidence: pdp10-testkit/manifests/
PDP6-GCC-PHASE-G-TIMING-TAIL-20261209-V578.json,
PDP6-GCC-PHASE-G-ADJBP-SCHEDULE-20261209-V579.json,
PDP6-GCC-PHASE-G-TIMING-POLICY-20261209-V580.json.
