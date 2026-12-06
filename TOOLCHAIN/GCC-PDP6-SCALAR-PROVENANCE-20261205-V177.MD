# GCC PDP-6 scalar predicate provenance (G5a3b2b, v177)

The current live v176a checkpoint already qualifies 2880
synthetic classifier probes and 192 guest executions. V177
continues on the exact v175a compiler, without modifying any
compiler implementation or replaying those guest images.

## Actual compiler acceptance trace

Replay the v175a scalar and v176a frame regression callers:
120 + 96 cases, with 16 identical overlapping configurations,
giving 200 distinct compilation configurations. The driver
-### output supplies the actual cc1 options; GDB source-line
breakpoints trace the three successful return sites of
pdp10_scalar_mem_p. No instrumentation is inserted into the
compiler binary. Every emitted assembly hash matches the
qualified predecessor. All 200 compilations exit normally.

| Accepted branch | Calls |
|---|---:|
| MEM_SCALAR_P | 1444 |
| Frame narrow | 0 |
| Frame SI | 0 |

15 branch/caller sites, 92 configurations with acceptances.
All accepted operands have VAR_DECL or PARM_DECL metadata,
integer type and known offset zero. Precision counts:
9 bits 524, 18 bits 604, 36 bits 316.
All 88 acceptances in gen_movhi are SI memory with actual
18-bit variable declarations. The narrow-slot predicate is
called with full-word objects in 12 observations of its
internal general predicate; these observations are not proof
that the narrower predicate accepted. Explicit extraction
recognizer sites also see full-word SI operands. Do not equate
general acceptance with physical word-promoted narrow storage.
Recognition attempts, including pre-reload and peephole checks,
are not counts of final selected instructions or guest paths.

No accepted anonymous, FIELD_DECL, pointer or nested MEM
shape observed. No frame fallback observed in this bounded
natural corpus, but two GDB-created positive controls trigger
the exact fallback return sites, with unflagged char declaration
metadata in QI and SI frame memory respectively. Initial
exploratory SI control lacking declaration attributes did not
trigger; final controls set actual metadata and alignment.
The controls prove trace observability, not natural producer
reachability. Do not remove the fallback merely because it
was absent in this corpus.

## Evidence and limits

Both retained-provenance audit passes reproduce the report.
Both retained-control audits reproduce the control report.
No second full compilation or new guest execution is implied
by those audit passes. The source identities, exact compiler,
GDB, six generated tables, inputs and output assembly hashes
are checked. Raw trace log hashes bound in final ledger.
Other producer and consumer paths not exercised by these
fixtures remain open. No new correctness defect established;
no compiler change, runtime rebuild, speed/RAM measurement,
cross-CPU sweep, installation or commit. DAS size deferred.

G5a3b2b bounded provenance complete; general predicate
closure not asserted. Next remaining scalar/standalone and
indexed/indirect pricing plus uncovered producer/consumer
domains, then alias/interference, register-pair, exceptional
RTL and cost-hook reconciliation. G2 and G5-G7 remain open.
source_complete=false, deployment_ready=false.

Replay tools:
  audit-gcc-pdp6-scalar-provenance-v177.py
  test-gcc-pdp6-scalar-trace-controls-v177.py
Both accept --git-root, --prefix, --work, --output and --audit.
Provenance also requires --build-gcc.

Candidate: HOME/tmp/gcc-task-g5-scalar-metadata-v175.FZ2Z5ozH/prefix-v175a.
Evidence: HOME/tmp/gcc-task-g5-provenance-v177.Gh7TnT1q.
Final manifest: PDP6-GCC-SCALAR-PROVENANCE-FINAL-20261205-V177.json.
SHA256: 1243744f8d72f3f1c5d75cae237e64b25861f361f7994e2d1ccc166f74b0f728.
