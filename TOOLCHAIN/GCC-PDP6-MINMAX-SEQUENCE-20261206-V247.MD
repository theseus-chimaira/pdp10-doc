# PDP-6 GCC signed and unsigned min/max sequences (v247)

22 previously unwitnessed alternatives of smaxsi3, sminsi3,
*umaxsi3 and *uminsi3. Four base/PDP6 71/72 profiles, 264 actual
printer sequences each, 1056 sequences / 2592 instruction words.
Actual generated table, selected predicates and operand constraints
including I/M/O, matching registers and profile flags. Independent
instruction fields, 54 RH18 literal relocations and five distinct
pool words per profile. All four printer objects identical.

Execute 3696 fixtures per ABI in both AAP and SIMH. Signed/unsigned
36-bit extrema, equality, direct/indexed memory, constants and
selected register overlaps. For unsigned compare inputs, independently
construct the expander's XOR sign-bit transformed values and compare
final result to the original unsigned order. This does not execute
the upstream expander itself. All ACs and two memory words checked,
stack pointer preserved. 124 positive guests / 14784 sequence checks;
four deliberately incorrect expected-result guests reject. Recreate
all fixture sources and independently replay all 64 images/maps and
parse both guest logs. Only two profile representatives executed
because all four printer objects match. No new timing, full RTL
reachability, all alias combinations or complete flag proof.

Prior v246 permanently registered in this turn. No compiler or
assembler changes; live tool and libc changes remain unqualified.
347/377 nonempty static templates witnessed; 30 unwitnessed. All 283
semantic reviews, 121 dynamic and 104 lowering roots remain.
The parallel KCC left-mask script was temporarily unregistered in
the repository-wide ownership check; separate from GCC test results.
No production installation or commit.

Registered test: tools/audit-gcc-pdp6-minmax-sequence-v247.py.
Private work: /home/theseus/tmp/gcc-minmax-v247.6IWra9td.
Manifest: PDP6-GCC-MINMAX-SEQUENCE-FINAL-20261206-V247.json.
SHA256: 3bdf400935d207495f9fd61dd2f16ae809a2bf430ad9932773df4ccb957a0e78.
source_complete=false, deployment_ready=false.
