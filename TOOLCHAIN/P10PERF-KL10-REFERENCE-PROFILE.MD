# KL10 DFKFB class observation

## Scope and usage

The kn10-kl-perf executable is an optional KLH10
KLX batch core, built in a private copy of KLH10 sources by
daimos-tools/build-kn10-kl-perf.sh. The production KN10-KL,
KN10-KS and other emulators are unchanged. The p10run dispatcher
explicitly selects the new backend only with --emulator klh10-kl,
which requires --machine kl10. The existing KS10 backend names
and default SIMH selection are unchanged.

    export TMPDIR=${TMPDIR:-$HOME/tmp}
    P10PERF_KL_V1=1 p10run --machine kl10 --emulator klh10-kl \
        --mode deposit --workdir "$TMPDIR/kl10-perf" probe.s
    p10perf report "$TMPDIR/kl10-perf/guest.report.txt"

The P10RUN_BATCH_V1 loader is section-zero only (18-bit addresses)
and allocates 256K words. It uses the KLX native extended-address
apr_creep execution loop, counted-step execution and the native
low-core breakpoint. It does not claim general extended-section
batch support. The adapter follows the existing counted-step KS
adapter design without modifying that adapter or the KLH10 checkout.

## Observation and historical reference

The profiler hooks completed outer dispatches in apr_creep.
It observes the instruction word, its computed effective address
and mode. The terminal program HALT is excluded; recorded
instructions plus one must equal the batch step count. Paging,
user mode, global/extended addresses, nonzero PC section,
interrupt/trap dispatch, UUOs, XCT and I/O invalidate the profile.
Indexed and indirect local instructions are counted but unmatched.
No additional guest memory accesses or per-instruction log.
54 diagnostic-case and 512 unmatched-opcode uint64_t counters
consume 4528 bytes, plus small fixed state. Disabled profiling
does not record instructions.

The 23 supported explicit DFKFB case classes are 5, 6, 7, 8,
10, 11, 13, 22, 31--35, 39--48. No general timing is assigned
to other opcodes. Shift references are restricted to the exact
published counts. Stack and byte paths and the operand-dependent
multiply/divide diagnostic cases are not assigned costs.
No inference of cache hit/miss state is made.

P10PERF_KL_V1, P10PERF_KL_CASE_V1, P10PERF_KL_UNKNOWN_V1,
P10PERF_KL_END_V1 are the new profile protocol records.
The model identifier hashes the patched source files. The
analyzer p10perf.py validates the successful HALT report,
case identifiers, counts and reconciled total. It uses
kl10-dfkfb-v1.tsv as the sole numeric reference and records its
SHA256 separately. No timing constants are duplicated in C.

Reference: DEC EK-0KL20-IN-001, pp. 10-26--10-28, DFKFB
diagnostic example, full 40 ns clock, AC block 0, CACHE: 0 1 2.
See P10PERF-KL10-REFERENCES.MD for the original
visually audited values and the distinct DEC-2065 ZOTZ dataset.
The latter is not mixed into this executive-mode observer.

Matched diagnostic class counts do not establish original
fixture, cache state, memory scheduling or loop equivalence.
The reference-cost subtotal is neither calibrated elapsed
time nor a lower bound. compare rejects these profiles even
when every instruction has a matched reference class.

## Verification

The registered pdp10-testkit test tools/test-p10perf-kl10-class-observer.py
passes with the private staged dispatcher/analyzer and with
the installed tools. It covers:

- Four matched instructions (MOVEI, MOVE from AC, ADD from
  memory, MOVEM), actual result 5, proxy subtotal 1960 ns.
- Repeat determinism and disabled-profile image equality.
- Indexed MOVE and IMULI unmatched, actual result 6, subtotal
  1000 ns for the two matched instructions.
- All 23 supported class identifiers (25 executed instructions,
  24 matched, one indirect JRST unmatched), actual result 0.
- XCT invalidation, unsupported case rejection and rejection
  of speed comparisons.

The installed KS10 profile test, original reference interface
test and KL10 reference test also passed during the original
qualification. No full compiler matrix or physical timing
calibration was performed. KL10 remains outside the existing
canonical compiler test matrix.

Build evidence: HOME/tmp/p10run-kn10-kl-perf-v1.fcnWil.
Staged tools: HOME/tmp/p10perf-kl10-stage-v10.XhNy7jxd.
Prior installed tools retained at HOME/tmp/p10perf-v10-install.0JaxErbt.

Installed SHA256:
p10run dc8ba9ff96e8eb1148caeb87f70c51a3be89d2af217d73f662a30510150223d4
p10perf e69995db7d08c10e2b987e5416d14f3837b132fb798ae33daf3aad2fcf0bb6a9
kn10-kl-perf-v1 c771d3a1454f86438f22a68fdeaa661f87c19c0509bb09070d2f3faa9d030684

Next: recover exact DFKFB and DSKFA fixtures, establish cache
and memory configurations, then calibrate microarchitectural
timing. Extend the KL10 batch ABI only when an actual extended
address workload requires it.

2026-12-15: the canonical class-observer test passed all six guest
runs on a fresh current KLH10 build and current analyzer. Evidence:
HOME/tmp/p10perf-common-consolidation.WmZTw4. No live installation
or new hardware calibration.
