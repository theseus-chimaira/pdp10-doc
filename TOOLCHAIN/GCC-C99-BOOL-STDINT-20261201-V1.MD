# GCC C99 Boolean bitfields and native stdint.h

Date: 2026-12-01. Compiler 5ea1090d; testkit 9321c326.

## Implementation

Strict C99 Boolean fields have one value bit, independently of
the nine-bit storage width of a Boolean object. Diagnose wider
fields in strict mode, including typedef-qualified and unnamed
fields. Unnamed zero-width fields remain valid. GNU99 retains
the existing storage-width extension without pedantic mode;
pedantic mode diagnoses it and widths above storage are rejected.
Valid field code generation and target layout are unchanged.

The bare-target stdint.h is compiler-owned and installed by the
normal USER_H mechanism in t-none. It provides the native least,
fast, maximum and pointer integer families. Least widths are
9/18/36/71, fast widths 36/36/36/71, and maximum width 71.
Explicit raw-72-bit mode selects 72 for the wide families.
No false exact-width 8/16/32/64 aliases are supplied. Pointer
integers have one 36-bit word of storage. Size and pointer
difference limits have the actual GCC long types, and narrow
limit and constant macros have the promoted int type. The
freestanding library does not supply signal or wide I/O types;
their optional limits are not invented.

## Acceptance

- 220 targeted cells: baseline 88 pass, 88 compile_fail and
  44 unexpected_compile_success; 220 pass staged and installed.
  Both original 44-cell cohorts recover. The new 44-cell header
  contract is a separate recovery. Legal Boolean and GNU99
  extension controls retain all 88 baseline assemblies.
- 110 exact Boolean diagnostic and integer-header probes pass
  staged and installed. Includes raw-72-bit compilation,
  native mode, strict C99, GNU99, GNU89 header use, constant
  macro and limit types, and absence of false exact-width types.
- 468 adjacent guards pass both before and after: all 424
  positive assemblies identical and 44 negative cases rejected.
  All measured paired image and BSS sizes are unchanged.
- Installed replay uses normal compiler header search with no
  staging include path. Installed compiler and header match the
  accepted staged artifacts. Inventory and ownership audits pass.

No full testkit sweep, complete C99 conformance, raw-72-bit
guest execution, peak RAM or execution speed claim.

Installed cc1 SHA256:
f4cea055351739d64432ed322b506b451af4553cf37cf5ad46328faadb77c754.

Installed stdint.h SHA256:
8b3e486d524ed79cd1f4635d95cb3b140dbe5b5ef297f144f4423889a8573bd6.

Original 679-outcome failure baseline: 635 recovered, 44 queued
(UCN identifiers). No other failure cohort freshly replayed.

Evidence: pdp10-testkit/manifests/PDP10-GCC-BOOL-STDINT-20261201-v1.tsv.
Raw evidence and pre-installation backup:
$HOME/tmp/gcc-bool-stdint-v1.LxHYhR.
