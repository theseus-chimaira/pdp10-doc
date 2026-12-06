# PDP-6 GCC packed SF fields and 36-bit RTL constants (v197b)

## Defects and repairs

The v196a packed-coordinate recognizer excluded SFmode. A 54-bit packed
record with a single-precision field and two nine-bit guards failed the
mixed-stride oracle at O0/O2/Os on both PDP-6 models (exit 1, fail_id 3).
In expr.c, admit only full-width nonextended SF fields and use the
existing physical word/byte-coordinate and scalar slice helpers. Convert
the assignment operand to SFmode before reinterpreting its bits. Preserve
volatile MEM attributes and return the stored representation without an
extra read. No new runtime helper or ABI change.

The first candidate v197a passed the mixed-stride controls but failed
optimized constant assignments in the broader root test. The generic
REAL_VALUE_TO_TARGET_SINGLE path discarded the low four target bits;
integer reinterpretation also assumed a 32-bit host chunk. The inverse
reader supplied only two 16-bit pieces to the PDP-10 decoder. In real.c,
pack and decode the entire 36-bit SF representation, clearing padding;
in emit-rtl.c, use the actual destination width for constant extraction
and require an exact round trip before representing an integer word as a
floating constant. This fixes the conversion rather than suppressing
optimization. The host long must hold 36 bits; the tested host is LP64.
Noncanonical arbitrary encodings are not newly qualified.

## Qualification

- Three new independent fixtures in pdp10-testkit, 48 configurations:
  base/PDP-6, 71/72-bit integer ABI, O0/O1/O2/Os. 96 fresh guest PASS
  results (AAP and SIMH). Three v196a negative controls, six expected
  guest failures. The tests include named and indirect roots, volatile
  storage, by-value parameters, local and continuous packed storage,
  postincrement, adjacent-field guards, known exact SF encodings and
  both constant reinterpretation directions.
- Recompiled all 572 v196a historical configurations; their assembly
  identities match exactly. Retained 1144 previous execution results
  after validating historical artifact hashes and unchanged driver,
  assembler, linker, emulator, library and recorded source identities.
  No claim of fresh execution for those 572 configurations.
- Source-rebuilt all 20 runtime archives (263 member instances), using
  the recorded recipes; identical bytes. Recompiled 72 G3 objects and
  checked six generated compiler table hashes; all identical.
- The bounded v196a source ledger did not include emit-rtl.c or real.c.
  Bind the old emit-rtl.c to the committed baseline and old real.c to
  the v120 floating manifest. Both current identities are recorded.

Candidate: HOME/tmp/gcc-packed-sf-v197.nauzWRgi/prefix-v197b.
Manifest: pdp10-testkit/manifests/PDP6-GCC-PACKED-SF-FINAL-20261206-V197B.json.
SHA256: 287d3215f8eed03d9554e9595a04db383558e14dfcc71cfc7a905a5c412d8bec.

The repair is qualified within the tested domain. Mixed-stride SCmode,
other pair layouts, repeated middle-word accesses and exact volatile
transaction semantics, natural AC0 interference, derived-address
reachability and remaining G2/G5-G7 coverage are still open. No measured
RAM/speed improvement, production installation or commit; full
cross-CPU and final ledger qualification remain deferred.
source_complete=false, deployment_ready=false.
