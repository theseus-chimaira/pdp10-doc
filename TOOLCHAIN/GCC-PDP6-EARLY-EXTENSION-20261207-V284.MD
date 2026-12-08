# PDP-6 GCC early extension elision v284

## Implementation

Register extension elimination must precede branch shortening. A physical
zero-word operation cannot be represented as a one-word skip target.
Previously the HRRZ, zero_extendqisi2, zero_extendhisi2, zero_extendsi,
*extendqisi2, extendhisi2 and sign_extendsi printers could emit nothing
based on previous physical register definitions.

The new MACHINE_DEPENDENT_PRE_SHORTEN_BRANCHES hook runs after the
final no-flow splits and EH region conversion, immediately before
shorten_branches. The PDP-10 target uses it to call pdp10_elide_extensions.
No other target is affected by the hook unless it defines it. The pass
walks the RTL chain once, removes only proven redundant same-accumulator
integer extensions/masks, and recomputes the proof against surviving
instructions. AC0, frame-related operations, non-hard registers and
unproved inputs are retained. The physical leading-bit proof ignores
deleted ordinary instructions and stops at control flow, inline asm,
unknown or partial writes. The seven printer paths no longer elide.
The remaining one-/two-word sequences retain their previous semantics
and the sign-extension choice of two-word sequence may still use the
physical register history. This does not resolve other late output
choices or assert a general proof for every RTL producer.

## Bounded validation

The complete original v279 natural grid was independently recompiled,
assembled, linked and executed with private v284. All 68 configurations
pass and all 136 AAP/SIMH outcomes pass. All 68 complete object files
are identical to v277. Aggregate fixture text segment size remains
53505 words (not an OS RAM measurement). All 24 original trace cells
were measured again: 12492 printer calls versus 12576 in v283, exactly
84 late extensions removed, no underestimates, 29 remaining differences.

The actual early RTL pass was also exercised on detached instruction
chains, seven patterns by twelve contexts, base/PDP-6, ABI 71/72, O0/O2:
672 cases pass. Cases cover positive constant history, chained elisions,
unknown input, label/barrier/jump, inline asm, deleted definitions,
overwrite, partial write, AC0 and frame-related instructions. The
instrumented seed assembly remains identical to the uninstrumented
seed. First probe used a non-exported inline GCC helper; the corrected
probe calls recog and succeeds. The failed logs remain in private work.
No exhaustive skip/branch producer proof or full G2/G5 rebind is claimed.

Remaining trace observations: code 30 (14), movdi (6), extv_memsi (5),
extv_reg (4). All are overestimates in this observed domain. Review
metadata, partial-pair and shared extraction selection independently.

Two manual tests registered in pdp10-testkit. The ownership audit still
reports 36 pre-existing unrelated issues. No install or commit. v261
last integrated, v284 private bounded candidate; G2/G5-G7 remain open.

Manifest PDP6-GCC-EARLY-EXTENSION-20261207-V284.json
SHA256 404dd81ec28c124657a3022bf7e95b687b6735f2a20936e1e4da66db93b3a8bc.
Private work HOME/tmp/gcc-pdp6-early-extension-v284.9LPcgMQ8.
