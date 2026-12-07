# PDP-6 GCC static witness rebind v251 (compiler v248)

Complete the remaining three historical printer matrices for the
frozen v248 compiler, private retained V8 DAS.

- Count: 3818 exact cases, 51 paths, 42 pending witnesses rebound.
- Boolean/halfword: 16272 cases, 128 paths, 83 pending witnesses rebound.
- Transfer/arithmetic: 5208 cases, 45 paths, 34 pending witnesses rebound.

All twelve profile objects, printed bytes, script hashes and seed
outputs equal v237-v239. Total 25298 freshly replayed printer cases,
159 pending witnesses rebound, 188458 historical machine intervals
retained (not newly measured). All 352 candidate static witnesses are
now rebound to v248; 27 genuinely unwitnessed paths remain. All v250
producer and observed-form evidence remains current for v248.

First movement replay failed because the v250a wrapper generator omitted
the old global probe label; use the actual versioned wrapper contract
for movement and logic. Both matrices then passed. This was an audit
harness error, not an assembler or compiler defect. Two consolidated
reports byte-identical. No new guest runs or production deployment.
The subsequent v252 compiler repair has a different identity.

Private work: /home/theseus/tmp/gcc-rebind-v251.5GT5PmFg.
Manifest: PDP6-GCC-STATIC-REBIND-FINAL-20261207-V251.json.
SHA256: ef3a30c04c0d4294a8ce25cdf3bef877b6c09672012102c9c1c6b682b91f3549.
source_complete=false, deployment_ready=false.
