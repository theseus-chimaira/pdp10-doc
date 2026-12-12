# PDP-6 GCC Phase G5 bounded acceptance (V584)

Installed GCC V570, source db4f7b080241dfd96e2092cfef2bece3116a1eb9.
The nine G5 control-flow requirements and enumerated bounded G5
root/form reference review pass. G6 data layout and G7 optimizer
acceptance remain separate. No KA10 promotion, universal timing
claim, or full V54 release acceptance.

## Control flow

V581 uses a single versioned independent integer C regression with
nine failure bits; all groups run regardless of a previous failure.
Signed/unsigned char and short comparisons, int/char/short switches,
nested switches, packed bitfield selector side effects and neighbor
preservation, forward/reverse/empty char and short pointer loops.
All 16 base/pdp6, 71/72, O0/O1/O2/Os configurations pass, 32 AAP/SIMH
guest results. Independent DOBJ/DXR replay checks every link. These
are integer tests, not a floating-point operation regression. The
historical -mpdp6-float switch is obsolete in the current driver;
-march selects the supported CPU profile.

## Runtime archive delta

The V345/V347 historical inventory predates installation of eight
corrected V353 heap/stdio archives. All eight current archive hashes
equal the V353 candidate hashes. The 102 V353 optional caller pairs
and 408 model outcomes are retained, all 2180 recorded artifact hashes
rechecked. V582 reproduces all eight changed members using the current
DAS and a rebuilt versioned observer, with exact object equality and
instruction/data provenance. The historical observer path no longer
has its recorded binary hash: it was not reused as a trusted binary.
The ordinary rebuilt DAS matches the installed DAS byte-for-byte.

Of 472 normalized unlinked forms, 33 are new relative to V345. V584
maps 24 to other existing bounded form references; V583 measures all
nine remaining shapes (939 independent model/result cases, zero
mismatches): LDB, DIVI, SUB, two relocated CAMGE, SKIPL, SKIPE, HLL,
HRRI. The CAMGE literal is the actual word 400000000001 (octal),
with selected final core addresses, not a claim about prelink timing.
The other 255 members retain historical identical archive evidence.
Unlinked form matching alone is not exact linked timing. Existing
EA/alias/relocation/exceptional and unknown-runtime policies still
apply. No claim that all V353 runtime execution states were remeasured.

## Consolidation

V584 verifies the installed V572 identities and cost-only change
boundary (1386 identical target objects), binds 508 original roots
(283 semantic, 121 dynamic, 104 lowering) to the current reviewed
references, and retains the 630-definition disposition inventory
(533 candidates including four narrow integer-to-floating definitions,
91 excluded, six metadata). 450 static dispositions and 553 dynamic
forms are accounted for; 12 pre-elimination assembly rejections have
actual elimination witnesses, not executable unsupported forms.
4306 watched request contexts and 126 no-data-core contexts retain
their existing scope; the latter are verified against actual encoded
instructions, not instruction fetch traces. V580 supplies the seven
residual dynamic timing and four static loop policies. All 263 runtime
members are accounted for. Zero unresolved enumerated reference rows
in this review. Historical negative controls and source hashes remain
bound; no claim of a new comprehensive source audit or full G6/G7 gate.

V581-V584 add no GCC/DAS/AAP production source changes. The test
driver initially used an obsolete float option during capability
checking; the supported -march profiles were used for the final
matrix. V582 initial harness encountered a stale historical observer
identity and two Path/string hash-call errors; rebuilt observer and
artifact revalidation passed. These are harness issues, not target
failures. No commit or installation change.

Manifests: PDP6-GCC-PHASE-G5-CONTROL-20261209-V581.json,
PDP6-GCC-PHASE-G-RUNTIME-DELTA-20261209-V582.json,
PDP6-GCC-PHASE-G-RUNTIME-POLICY-20261209-V583.json,
PDP6-GCC-PHASE-G5-ACCEPTANCE-20261209-V584.json.
V584 SHA256: 6c7a1ab0bfccfa957d6e6a66f7b4a40850142b5bf573fed94feba4dc6f362d29.
