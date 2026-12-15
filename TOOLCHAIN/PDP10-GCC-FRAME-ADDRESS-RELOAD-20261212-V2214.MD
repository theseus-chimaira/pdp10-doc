# PDP-10 GCC frame-address reload correction V2214

2026-12-12. Installed correction to the V2213 consolidated compiler.

## Fault and correction

V1658 admits rematerialization of a local frame address represented by
UNSPEC_ADDRESS. Reload previously substituted that value-producing RTL
into memory addresses, including PLUS with an additional word offset.
This created invalid MEM addresses and caused internal compiler errors
in instruction recognition or final address printing.

In gcc/reload1.c, eliminate_regs now uses the existing narrow V1658
predicate to unwrap the frame coordinate only within a memory-address
context. Elimination folds the word displacement normally. Value uses
retain UNSPEC_ADDRESS and the required effective-address masking. No
optimizer is disabled and no address-validation rule is relaxed.

## Qualification and release

- Compiler commit: da9b6ee0d39345178c41f1229d2ff68c4739510e.
- Testkit commit: e982de9ac48e166fe4199c86a0fae880ed215ee1.
- Installed cc1 SHA256:
  79b80cef171b28427cc48d8a36557d64586a91e2c61be3a6f260298dcde08891.
- Both original DAIMOS translation units (dsh_exec.c and d6fs_boot.c)
  compile with their original Os PDP-6 options using installed cc1.
- Reduced four-array reproducer fails with V2213; V2214 native checks
  pass on SIMH and AAP at O0, O1, O2 and Os (8 cases). The same eight
  pass again after installation.
- Existing DSH aggregate and even-node stride tests pass on both
  emulators (4 cases); word-frame BLT tests pass at all four optimization
  levels on PDP-6, KA10, KI10 and KS10 (16 cases).

The candidate was linked from the hash-matched V2213 compiler build,
replacing reload1.o only. The installed cc1 was replaced atomically;
the driver and qualified runtime archives are unchanged. This is a
focused correctness release, not a new H1024/G462 or whole-system
qualification. Canonical DXR integration remains a separate task.

Regression: daimos-testkit/tests/validation/gcc-frame-address-reload/run.sh.
Local evidence: HOME/tmp/gcc-address-ice-v20261212-1.YKMIxJ.

2026-12-14 naming requalification: both C fixtures are byte-identical;
8/8 O0/O1/O2/Os SIMH/AAP cells pass with private cc1 SHA256
197ca892b96d3e8b3347713d1a6288532488e5edf9d6a696ec191bf28ac96c4f.
Evidence HOME/tmp/gcc-frame-address-reload.X3qfSR. No installation.
