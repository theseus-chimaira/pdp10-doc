# PDP-6 GCC packed store admission and SCmode transactions (v205a)

## SCmode transactions

The existing GNU-extension fixture and v202 transaction fixture
are mechanically combined by test-gcc-pdp6-sc-transactions-v205.py.
The independent word oracle checks raw floating encodings
0201400000001 and 0576377777777, assignment result and adjacent
storage. No new complex arithmetic implementation is introduced.

Sixteen base/PDP-6, native71/raw72, O0/O1/O2/Os configurations
pass 32 AAP/SIMH runs on v204c. The identical AAP observer model
checks 128 dynamic SCmode and 128 scalar control intervals.
Aligned pair stores write exactly two words; crossing stores
preserve boundary words and write the middle word without a read.
Loads access each required word once. Sixteen modified traces
with an extra aligned-pair read are rejected.

All sixteen assemblies recompile byte-identically on v205a.
The original images, maps, guest logs, observer model artifacts
and positive/negative traces are verified before retaining the
results. These tests do not establish static or by-value parameter
SCmode transaction coverage outside the dynamic named grid.

## Cost-admission defect

The v200 early packed-word-store expander splits a crossing
full-word store before instruction selection. movsi recognition
rejects the unsplit form, but pdp10_speed_cost_v6 and
pdp10_combine_pattern_ticks_v8 still assigned the ordinary MOVEM
price (5650 nominal ticks, six GCC units).

Both cost hooks now use the same packed-store position guard as
the movsi recognizer. An unsplit crossing destination returns
unknown instead of a misleading word-store estimate. Actual
expanded field slices retain their previous pricing. No MD,
runtime, ABI or general address change.

The synthetic recognition/cost grid uses real FIELD_DECL
metadata, aligned and three crossing byte positions, symbolic
and indexed addresses, plain MOVEM and field-slice controls.
288 records per compiler; 24 erroneous admissions corrected in
active PDP-6 speed profiles, 264 unchanged. Recognition results
are unchanged. The initial test expected an additive 645-tick
indexed MOVEM penalty; the existing modeled write schedule
overlaps the effective-address calculation. The corrected test
uses the actual ordinary MOVEM control and checks 5650 ticks.
This is synthetic admission evidence, not proof of natural
producer reachability or complete split-sequence pricing.

## Regression and boundaries

844 historical C configurations and 24 injected configurations
recompile identically (1688 + 48 retained guest results).
The 512 earlier scalar/DI/partial-wide transaction intervals
remain bound to their identical images and verified prior ledger.
All 20 archives / 263 members source-rebuilt identically.
All 72 G3 objects and six generated tables remain unchanged.
No code-size or speed change observed in this regression corpus.

Candidate: HOME/tmp/gcc-packed-sc-v205.BqNSuPN2/prefix-v205a.
Manifest: pdp10-testkit/manifests/PDP6-GCC-PACKED-PRICE-FINAL-20261206-V205A.json.
SHA256: e4ee02b5fa0f05d6724baede3aa1f08aeb04096ff447aa1a019aa69c81f623b3.

Remaining static/parameter SCmode transactions, scalar metadata
and frame fallbacks, natural late-split and derived address
producer reachability, exact price joining and G2/G5-G7 remain
open. No full cross-CPU sweep, production install or commit.
source_complete=false, deployment_ready=false.
