## 2026-12-07: PDP-6 GCC bounded nested expmed SUBREG repair v270

Extend v269 register-field normalization to HI->QI and bounded
nonparadoxical nested integer SUBREG chains. Replace the two
special blocks with one shared helper summing actual byte offsets
and checking each view's bounds/alignment. Preserve narrow-root
right justification in the existing generic expander. Baseline
96 complete wrong-result cells on both models before any change.
All 96 repaired cells and 24 distinct-DI-word O0/O2 controls pass:
2880 injected cases / 40320 positive checks. Rebind 48 direct
v269 cells / 1728 injections, all identical images; 112 natural
C cells also identical. Final slice 240 fresh and 320 retained
model outcomes. 625 compiled rows unchanged; of 170 compiler
objects only expmed.o changed. Retain 64 v269 target profile
states by dependency identity (not freshly executed).
Two final audits identical; 26 manifests, 5 manual tools.
No full historical restart, installation or commit.
v261 remains last integrated qualified compiler; v270 is a
bounded candidate. Failing inputs synthetic, natural C producer
reachability not established. Next review memory/extraction
SUBREG consumers, remaining reload/final cleanup and affected
producer/cost evidence. No arbitrary paradoxical-chain proof.
Manifest: pdp10-testkit/manifests/PDP6-GCC-EXPMED-NESTED-BOUNDED-20261207-V270.json.
SHA256: 174d86f452edf6c13053aa888fff1e8ee942d54be828621d9cc94209a7e79794.
source_complete=false, deployment_ready=false.

### Mechanism and limits

pdp10_bitfield_register_view is shared by store_bit_field and
extract_bit_field. It accepts a bounded QI/HI outer view, walks
only nonparadoxical integer SUBREGs with aligned and in-range
byte offsets, accumulates the bit offset, and returns the
original register. Rejected chains retain their old input and
bit number. The generic expansion computes the physical word
number and right justification of the root. No new temporary,
stack slot or instruction pattern is introduced by this
normalization. A HI root has its defined 18 bits in the right
half of an accumulator; the first three-bit field of its upper
QI now selects POINT 3 at position 20 rather than 29.

The baseline and repaired grids separate direct HI->QI from
nested QI/HI/SI/DI views, and unsigned read, signed read and
insertion into independent cells. All 16 target/ABI/optimization
configurations run for each of the six groups. Both simulators
reproduce baseline fail_id 3 for read/sign and 15 for write.
Each failed guest stops at its first wrong result, so these
failures do not count all individual wrong operations.
The repaired baseline grid uses equal DI words; the added
O0/O2 matrix uses distinguishable physical DI words sharing
their sign bit and checks the untouched word. Seven input
pairs per case and complete intended result checks.
The direct v269 grid is recompiled, independently linked and
compared with its previous successful images; all 48 cells
reuse the exact prior outcomes. All 112 natural C cells from
seven fixtures likewise retain exact images and model logs.

The audit checks compiler, source, script, assembly, object,
link image and model-log evidence including the old failures.
All 625 compiled machine table rows and generated instruction
files are identical. The build comparison shows only expmed.o
changed among 170 objects. The previous 64 profile states are
retained, not executed again. This is a bounded physical
integer field qualification, not an arithmetic DI proof or
a complete proof of every nested RTL producer. Paradoxical
chains, memory and ZERO_EXTRACT roots remain separate cases.
The natural C fixtures do not establish reachability of the
specific failing injected RTL.

Private work: HOME/tmp/gcc-expmed-nested-v270.bRaYynwO.
Compiler SHA256: e701ce821acfd6d3715a5cbb3e11e9507a9e8d5a2e0e69b3f9e630ff7aacd0a7.
