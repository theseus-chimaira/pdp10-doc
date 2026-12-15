# KS10 RTL batch timing backend

## Current build and model names

The canonical MOS/refresh preparation uses the previously qualified
v10 execution model, without promoting the later abort-admission
experiment. The earlier preparation stages are retained under names
describing their specific memory and timing behavior. They support
source-matched intermediate-model tests, not automatic fallback.

Build from the pinned clean KS10FPGA checkout with:

    python3 p10perf-ks10-rtl-prepare.py SOURCE PREPARED
    python3 build-p10perf-ks10-rtl.py --rtl PREPARED --destination NEW_BUILD

The development host uses the Alpine packages verilator and
verilator-dev (5.054-r0), with gawk and a host C++ toolchain.
The optional V117 mux cross-check uses the system iverilog package.
No private tool installation or VERILATOR_ROOT override is needed.
The builder supports --verilator and --verilator-root for alternate
installations. The generated engine uses obj/Vtb,
crom.dat and drom.dat. Keep NEW_BUILD in place because ROM paths are
compiled into the executable. Select it with P10PERF_KS_RTL_BUILD
and use p10run --emulator ks10-rtl. The installed command is
p10perf-ks10-rtl-batch. Source modules reside in rtl/; the current
batch harness is rtl/p10perf-ks10-batch.sv.

p10perf-ks10-rtl-prepare-abort-admission.py selects the separate
experimental CPU memory module. Its coincident capture/abort checks
do not establish full guest timing qualification. The canonical
preparation and this experiment each reproduced the corresponding
65-file pre-rename source tree after module-name normalization.
The canonical engine was rebuilt and passed the existing RTL batch
and report comparison test. Model hashes remain content-derived;
a new build requires new matched timing baselines.

The current focused regression is test-p10perf-ks10-rtl-batch.py;
the independent reference observer uses test-p10perf-ks10-class-observer.py.
Both passed with freshly built current backends and the current analyzer
in an isolated prefix on 2026-12-15. The live prefix lacked the required
canonical GCC freestanding archive; the tests reused the existing
qualified private toolchain. The production installation was not changed.
Evidence HOME/tmp/ks10-final-consolidation.eNYTKZ.

The following records the original qualification and installed
engine with historical names and fingerprints.

---

# KS10 RTL batch timing backend v1

Date: 2026-12-03. Status: installed, opt-in, validated for the sampled
compiler runtime workloads. No physical hardware calibration is implied.

## Model

The prepared v10 KS10 RTL executes the linked absolute guest image,
rather than extrapolating individual instruction costs from DSKFA
diagnostic-loop averages. It includes the existing cache, MOS memory,
refresh and ordinary page refill behavior. The harness uses a cold
cache and identity-mapped executive pages 0 through 377 (octal).
The image starts at or above 1000 octal, with initialized image and BSS
ending at or below 400000 octal. Bootstrap and terminal HALT execution
are excluded: timing covers the first guest instruction load through
the terminal HALT instruction load. The first instruction fetch is
therefore excluded. One modeled T clock is nominally 150 ns.

The arithmetic-overflow monitor vector at physical 421 octal executes
JFCL, as in the DSKFA environment; its work is charged to the triggering
guest interval. Ordinary executive identity-map translation refills
are admitted, but unsupported fault paths, I/O, UUOs, XCT and unsupported
control transfers reject the run. There is no silent timing fallback.
The harness uses aggregate opcode counters, not an instruction trace.
Cache accepts and arithmetic traps are counted separately.

## Integration and use

p10run-backend-v4_20261203 accepts --emulator ks10-rtl explicitly.
The adapter validates the batch request and absolute DXR image,
runs the prepared Verilator executable and validates aggregate
accounting and guest result words. p10perf-v11 reads the distinct
p10perf-ks10-rtl-v1 schema and compares complete profiles with identical
model identifiers and explicit same-workload confirmation. The old
KLH10 diagnostic-class reference schema remains non-comparable.
The model identifier hashes the adapter, executable and ROM files.

Installed engine:

    $PDP10_PREFIX/share/daimos-tools/ks10-rtl-v1-20261203-01

Set P10PERF_KS_RTL_BUILD to this directory before selecting ks10-rtl.
For two successful guest reports:

    p10perf report --json baseline.report.txt
    p10perf compare --same-workload baseline.report.txt candidate.report.txt

The default emulator and default test matrix are unchanged.
The optional focused test is tools/test-p10perf-ks10-rtl-batch.py
in pdp10-testkit (registered manual in SPECIAL_TESTS.tsv).

To build a new engine from a clean upstream KS10 FPGA source checkout,
use the existing preparation pipeline in daimos-tools:

    python3 p10perf-ks10-rtl-prepare.py SOURCE PREPARED
    python3 build-p10perf-ks10-rtl.py --rtl PREPARED --destination NEW_BUILD

The builder requires Verilator, gawk and a host C++ toolchain.
An alternate Verilator executable/root can be supplied explicitly.
Use new destination names. ROM paths are compiled as absolute paths:
do not relocate a built engine. Rebuilds can have different model
identifiers even with equivalent sources.

## Verification

The full private candidate sweep exercised the 80 registered runtime
fixtures, each with GCC O0/O2 and KCC noopt/opt (four jobs).

| Metric | Result |
| --- | ---: |
| Semantic passes | 320/320 |
| Guest instruction intervals | 624894 |
| T clocks | 11263603 |
| Nominal aggregate ns | 1689540450 |
| Distinct opcodes | 122 |
| Cache accepts | 613911 |
| Arithmetic traps | 899 |
| Complete profiles | 320/320 |
| GCC faster/equal/slower | 80/0/0 |
| KCC faster/equal/slower | 80/0/0 |
| Host sweep seconds | 81 |

The initial prototypes exposed two harness defects: refusal of ordinary
page-table refills and omission of the arithmetic monitor vector. Both
were corrected before the final sweep. No upstream CPU semantic change
was necessary. The development sweep selected the RTL adapter explicitly
through the native runner override with klh10 metadata; these reports
are distinguished by the explicit adapter name and RTL record marker.
They are not KLH10 execution measurements.

Private sweep model:
6a59c84937b2886be47baf22f72c8aa806def49c3a08466e905003182104736c

Evidence: HOME/tmp/p10perf-ks10-rtl-runtime-v3.tiuM8vj6/run-v1-klh10-v1
Private build: HOME/tmp/p10perf-ks10-guest-rtl-v1.ew9VIJ6x

The separate persistent installed rebuild passed the focused batch and
comparison regression: guest result validation, repeatability, 45-clock
three-instruction baseline, shorter candidate, reverse regression,
corrupt/mismatched report rejection and unsupported XCT rejection.
The legacy KS10 proxy test also passed. The full 320-cell sweep was
not repeated on the installed rebuild. Ownership audit: 645 scripts,
zero issues.

Installed model:
99e77a064132cd108910fd467b16e443a0c26aea669a3dc327fc172dea32f1e9

Installed SHA256:
- Vtb: c972f5a5bb43c74d76b6e2276d74547bece90784535a34860fc6dcf80ef89302
- crom-v1.dat: c96be3110a0c2805d6b668e1d049964dfd8b058e680effefb7f3a140a5fba90d
- drom-v1.dat: 946a18ca9be140f62fb48e038637ae528107298e2a3f49da4d4e328f85d2fdd5

## Remaining scope

Larger compiler benchmarks and additional supported instruction paths
can drive further validation. This is a nominal RTL timing model, not
exhaustive historical hardware reproduction. Do not mix model IDs
or compare with the diagnostic reference proxy. Continue with KL10
compiler-facing timing before extending optional stack profiling.
