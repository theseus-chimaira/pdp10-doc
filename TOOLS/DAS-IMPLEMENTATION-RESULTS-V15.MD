# DAS: consolidated native implementation reference V15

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
