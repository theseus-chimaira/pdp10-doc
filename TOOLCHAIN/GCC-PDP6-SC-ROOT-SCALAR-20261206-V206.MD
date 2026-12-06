# PDP-6 GCC static/parameter pair transactions and scalar provenance (v206)

## Scope and compiler identity

Evidence-only checkpoint on the exact v205a compiler. No compiler,
MD, runtime, ABI or installed tool change. The prior final ledger
and all recorded source/tool/archive identities are checked.

## SCmode storage

Derive three variants of the v205 storage fixture: fixed-index
named root, variable-index by-value parameter and fixed-index
by-value parameter. Reuse its original type and raw SF word
oracle, with no new complex arithmetic implementation.
Check assignment results, both full 36-bit components, adjacent
bits and caller object preservation. The marked intervals in the
parameter functions exclude the by-value copy and check the
access to the private memory-home object.

The v206 observer derives from the v205 observer's exact generated
CPU and adapter sources. The only new observation reads the
recorded parameter base directly from core storage without
modifying simulated state. Boundary DPB/halfword stores in the
fixed paths require combined read/write requests; variable
paths require separate read/write requests. Middle full words
require write-only requests. Loads read each required word once.
All 48 configurations (three variants, base/PDP-6, native71/raw72,
O0/O1/O2/Os) pass 96 AAP/SIMH runs and 48 modeled AAP traces:
384 SCmode and 384 scalar control intervals. This closes the
bounded static/dynamic named and by-value whole-pair grid, not
every possible C program or physical hardware timing.

## Scalar predicates

Replay the original 200 v177 provenance configurations plus 96
newer packed-root/parameter configurations on v205a. Compare
all 296 assembly hashes against the current regression ledger.
Successful return sites are anchored to exact current source
lines. An initial trace run counted form-feed characters as
source line breaks; the final run uses newline-only counting,
verified against GDB's three distinct return instructions.
No initial partial run is counted.

1480 accepted calls across 16 caller/branch sites, all from
MEM_SCALAR_P; 1268 VAR_DECL and 212 PARM_DECL, integer type and
known zero offset. No naturally reached frame fallback in this
corpus. The two positive synthetic controls do reach the actual
frame-narrow and frame-SI return sites.

The supplementary declaration grid compares VAR_DECL,
PARM_DECL and RESULT_DECL with char/short/int metadata, QI/HI/SI,
symbol/frame/nested addresses, scalar flag and unknown/zero/
nonzero offsets. 162 shapes times three declaration classes
times twelve profiles = 5832 probes. All match the independent
expected classifier contract. Nested addresses reject; the
destructive narrow-slot predicate additionally requires SI,
nine-bit declaration and known zero offset. These are synthetic
metadata classifications, not proof of natural producer
reachability. Preserve both general frame fallbacks.

## Evidence and boundary

Compiler remains HOME/tmp/gcc-packed-sc-v205.BqNSuPN2/prefix-v205a.
New work: HOME/tmp/gcc-sc-static-v206.9FO7K1gx.
Manifest: pdp10-testkit/manifests/PDP6-GCC-SC-ROOT-SCALAR-FINAL-20261206-V206.json.
SHA256: aeb6e1c7828ed39c202843343145581d0d20e032c246c84d891fbc629cb1d71f.

908 natural configurations including the two supplementary
SCmode grids, 1816 recorded guest results; 24 earlier synthetic
configurations / 48 guest results remain bound to v205a.
1536 total modeled transaction intervals, 512 SCmode.
Future compiler candidates must rebind the v205 and v206
supplementary grids as well as the main 844-cell regression.

No new compiler defect found in the completed bounded matrices.
General frame-fallback producer reachability outside this corpus,
derived addressing, natural late-split provenance, instruction
price joining, and G2/G5-G7 remain open. No runtime rebuild
needed for an unchanged compiler. No RAM/speed claim, production
installation, commit or full cross-CPU sweep.
source_complete=false, deployment_ready=false.
