# KCC v61y: lexical bindings and external linkage

KCC ff33f0a, pdp10-testkit 4432a131. Based on v61x.

## Implementation

Object and function extern declarations previously selected a linked
symbol behind an automatic shadow without installing a new lexical
binding. Subsequent references still used the shadow. Block-local
declarations could also change the permanent symbol's type and expose
a closed block's prototype, array completeness or external name.

scopeextern_v61y in ccdecl.c shares the declaration-binding path.
findlinksym in ccsym.c replaces findgsym and searches for the linkage
identity, including retained expired external references. A new lexical
binding uses an existing SYMBOL cell with SF_SCOPEALIAS and Ssym
pointing to the canonical symbol. It owns the visible declaration type.
Repeated declarations reuse the same block binding. Same-block conflicts
with automatic declarations are diagnosed. A previously unseen external
uses the existing local-symbol path until scope exit. Expired aliases
remain hidden and are reclaimed with other locals; they are not promoted
to the global linkage list. primary in ccstmt.c creates an identifier
node referencing the canonical symbol with the visible declaration type.

Only a visible prior declaration contributes its composite type.
Hidden linkage can still be checked for compatibility without inheriting
its hidden array dimensions or prototype. A later file-scope declaration
of an expired external also starts with its declared type. No symbol
structure, KIR format, runtime ABI or generated data storage expansion.

The legacy KCC policy of resolving a hidden file-scope static to its
internal linkage identity is preserved for the historical scope-2.c
test; this is not a new portable ISO C guarantee for mixed linkage.
Not an exhaustive audit of compatibility between all disjoint,
unreferenced declarations, or legacy non-GAS symbol mapping.

## Verification

- scope-1.c and scope-2.c: 44/44 passes, previously 44 runtime failures.
- New nested object/function/array/late-external test: 22/22 passes.
- Nine negative sources and two compile-only prototype sources:
  202/202 passes. The compile-only calls are not executed.
- Existing hidden-prototype diagnostics: 320/320 passes.

| Cohort | Cells | Pass | Compile fail | Run fail | Timeout | Policy fail | Unexpected compile success |
|---|---:|---:|---:|---:|---:|---:|---:|
| Runtime v61x | 416 | 259 | 0 | 145 | 12 | 0 | 0 |
| Runtime v61y | 416 | 303 | 0 | 101 | 12 | 0 | 0 |
| Scope/linkage guards baseline | 740 | 499 | 26 | 44 | 0 | 17 | 154 |
| Scope/linkage guards v61y | 740 | 723 | 0 | 0 | 0 | 17 | 0 |
| Historical compilation replay | 1042 | 892 | 84 | 66 | 0 | 0 | 0 |

Exact failure identity comparison: runtime removed 44, guard removed 224
(including new tests), historical unchanged. No added failure keys.
Runtime remainder:
pdp10-testkit/manifests/PDP10-KCC-RUNTIME-REMAINING-20261128-v61y.tsv.

Host-built KCPP/KCC1 and integrated compiler assembly agree for the
new scope fixture and existing v61w VLA and old-style parameter fixtures
in opt/noopt modes. Full KCPP/KPARSE/KGEN/KOPT output agrees without
optimization. All six full-phase output programs pass on PDP-6.
Existing exact 27-bit floating phase transport passes in both modes.
The scope fixture is registered in the phase identity test.

## Native footprint and installation

PDP-6 object text words (same v61x cross-compiler, identical flags):

| Unit | Before | After | Delta |
|---|---:|---:|---:|
| ccdecl | 14363 | 14438 | +75 |
| ccstmt | 9400 | 9420 | +20 |
| ccsym | 3216 | 3238 | +22 |
| Total | 26979 | 27096 | +117 |

Data and BSS unchanged. Existing linked declarations need one temporary
symbol per distinct block binding; no persistent fields added. Peak
compiler RAM, full native phase footprint, self-hosting and execution
timing not measured.

Installed integrated compiler via local.tar.gz into PDP10_PREFIX.
SHA256 75db04d0dbb673ddf47e168741f0ec5650313cf5f161343e147ab3ea39e8896d.
Archive SHA256 b40308f449e8dcd36768a47366091d803d80e12d68bdb87301e7f6a1f65ecdc2.
Native phase executables not installed.

Evidence: HOME/tmp/kcc-extern-scope-v61y.zBWWiI.
Next: investigate 991014-1.c, in particular the target word-address
representation versus the test's byte-linear pointer assumption.
101 runtime failures and 12 timeouts remain in the active runtime cohort.
