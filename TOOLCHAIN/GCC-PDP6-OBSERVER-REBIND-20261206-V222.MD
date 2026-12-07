# PDP-6 GCC injection and transaction rebind (G5, v222)

## Qualified subject

Unchanged v220b compiler and retained v221 private host DAS, with all
20 exact rebuilt runtime archives. The v221 source snapshot is the
qualification subject, not the evolving current native DAS/DSH tree.
The first attempt correctly rejected live Makefile/source changes.
Recover the bound four source files from published commits
DAIMOS 21b1aea01695 and das 8b6bd4c71202, checking original SHA256.
Later DAS.SIXMD drift is also bound to the exact committed snapshot.
Record verification-time and publication-time live hashes separately;
no current V5 host or native acceptance is inferred. No concurrent
work was modified.

## Synthetic injection rebind

Re-run the original GDB injections, 12 split and 12 symbolic cells,
with the actual current cc1. 288 split and 576 symbol witnesses,
864 total. All probe and oracle assemblies and DOBJ objects are
byte-identical to the original qualified cells, including the
symbol storage object. Relink with current host tools and independently
replay exact extraction, DXR and map. Validate both retained guest
logs per configuration, 48 total. No new standard guest executions.

## Marked memory request contracts

| Domain | Cells | Fresh observer executions | Intervals |
| --- | ---: | ---: | ---: |
| Scalar and pair v202 | 16 | 4 | 256 |
| Wide fields v203 | 16 | 4 | 256 |
| SCmode v205 | 16 | 0 | 256 |
| Fixed/parameter/mixed SCmode v206 | 48 | 0 | 768 |
| Total | 96 | 8 | 1536 |

Bind every historical observer executable, generated source, model and
original input hashes. Retain 88 exact image/map/trace contracts; only
the eight changed O0 scalar/wide programs need new observations.
All 128 fresh marked intervals satisfy the existing exact read/write
sequence oracle. Revalidate 1408 retained intervals. Independently
compare all 96 images and maps to the v221 host replay. All 16 SCmode
negative traces remain rejected. The original v202 extra aligned
read remains reproducible in its retained trace and rejected by the
repaired contract; two v203 old negative cells (four guest results)
still have the expected failure code. No new negative guest runs.

The first independent verifier incorrectly split the fixed-parameter
variant name; recover the complete variant from the original v206
manifest, not a filename token. Both final verification runs are
byte-identical. The original observer and injection run is unchanged.
Raw GDB logs are retained with their actual hashes, not claimed
reproducible across separate host processes.

## Remaining work

Synthetic and transaction rebind closed for the finite existing grid.
Natural scalar/derived producer provenance and positive trace controls
still need current compiler binding. The 2253 current v221 forms retain
2141 existing policies and 112 pending exact joins; v222 does not
change that inventory. Current DAS V5 host changes require separate
requalification. G2/G5-G7 remain open. No compiler or assembler
change, production installation or whole regression sweep.
source_complete=false, deployment_ready=false.

## Reproduction

Work: HOME/tmp/gcc-observer-v222.oRYNEUoE. Prefix:
HOME/tmp/gcc-runtime-v221.7VFGSCf8/prefix-v221. Frame work:
HOME/tmp/gcc-frame-v220.5RpypukQ. Registered manual scripts:
audit-gcc-pdp6-observer-rebind-v222.py and verify-gcc-pdp6-observer-rebind-v222.py.
The first script verifies the exact run-time live drift and original
committed source snapshot; the verifier separately binds the later
manual drift. Original run-r2-v222, report-v222.json, verify-v222.json.
Final manifest: PDP6-GCC-OBSERVER-REBIND-FINAL-20261206-V222.json.
SHA256: 8053097de5d7373b3a8597aafc87474eda6ff3e27370aef52c971c69cdc19beb.
