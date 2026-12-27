# DAS native implementation reference

The authoritative command, syntax and format specification is `das/DAS.SIXMD`.
The current native assembler runs as one process with six overlays and one
fixed window; the matching bundle is DOVL. The host uses matching DAS and
DAS2 binaries with DASCTX. The current implementation preserves exact symbol,
literal, expression, macro, relocation and source-location semantics using
bounded scratch-backed storage. Preserve the native image/extent admission
limit and qualify actual image, temporary heap, stack and VM usage; do not
lower assembler limits or hide relocation errors. Host-only optimizers are
not mandatory native dependencies. Reuse shared object readers in DARC,
DLINK and OBJDUMP. DAIMOS TODO_USERSPACE.MD owns remaining qualification.

## Technical references

- [Engineering reference](DAS.MD)
- [Native overlays and scratch](../TOOLCHAIN/DAS-OVERLAYS.MD)
- [Memory optimization](../TOOLCHAIN/DAS-NATIVE-MEMORY.MD)
- [Long symbols](../TOOLCHAIN/DAS-LONG-IDENTIFIERS.MD)
- [Native source and object formats](DAS-NATIVE-FORMATS.MD)
- [Historical assembler comparison](DAS-HISTORICAL-ASSEMBLERS.MD)
- [Canonical production names](../TOOLCHAIN/PRODUCTION-SOURCE-NAMES.MD)

## Previous reference record

The following earlier overview is retained for historical context, not as the
current format specification.

DAS.MD and the current assembler/linker source own the actual
DOBJ1/DXR relocation and command contracts. DAIMOS TODO_USERSPACE.MD
phase 4 owns remaining size and native qualification.

Native DAS uses bounded scratch-backed state and a measured overlay
implementation. Preserve exact symbol, literal, expression, macro,
relocation and source-location semantics. The DOVL02 implementation
uses one active overlay window with explicit shared-state lifetime;
do not infer a general kernel overlay ABI. Preserve the existing
native image/extent admission limit and test actual linked image,
temporary heap, stack and VM; do not lower assembler limits or hide
relocation errors. Host-only optimizers are not mandatory native
dependencies. Reuse shared object readers in DARC/DLINK/OBJDUMP.
The existing accepted DAS overlay and shared-key reports remain
the detailed version-specific references.

Original historical documents: local Git ref `archive/documentation-before-v15-20261209` in the
corresponding repository. Browse that snapshot for exact original
reports, provenance, measurements, commands and negative results.

## Current focused regression qualification

2026-12-14: The canonical daimos-testkit runners are
`tests/validation/das-chain.sh`, `tests/validation/das-dynamic-window.py`
and `tests/validation/daimos-das-native-literal-buffer.sh`. Chained
loader host cases, literal-buffer positive and original-alias negative
control, and static/dynamic packer pairs with seven negative cases pass.
The dynamic fixture previously exported das_overlay_window but defined
the old versioned label; the corrected label matches the current packer.
No production assembler source, image or installed tool was changed.

2026-12-27: Basilisk host DAS and DAS2 build with
`-O2 -Wall -Wextra -Werror` after removal of unused host relocation
scans and phase-specific helper scoping (DAS 1437334). Host phase
transport, long identifiers, 36-bit words and BYTE expression checks
pass. The BYTE test consumes the canonical three-word DXR header.
The relative-layout forward case still executes correctly but does
not reduce text size (10 words in either mode); do not claim that
optimization is qualified. Native KCC overlay diagnostics remain
outside the host warning-free result.
