## 2026-12-07: PDP-6 GCC bounded expmed register SUBREG repair v269

Fix physical intra-word position loss in store_bit_field and
extract_bit_field for bounded QI/HI views of SI/DI registers.
Baseline unsigned extraction, signed extraction and insertion
matrices each complete all 16 cells before compiler changes;
all 48 fail on both models. Normalize relative bit number to
absolute position in the containing integer register before
generic SUBREG stripping. No new stack slots or MD patterns.
All 48 repaired main cells and 48 additional distinct-DI-word
cells pass: 2880 injected cases, 40320 positive result checks.
Additional DI tests distinguish both physical words and check
the unaffected word. All 112 natural C cells have exact
v268 image identity and reuse prior model results.
Final slice 192 fresh and 224 retained model outcomes.
625 compiled rows, 64 target profiles and generated instruction
files unchanged. Two final audits identical; 18 manifests,
4 manual tools registered. No full historical restart,
install or commit. v261 remains last integrated qualified
compiler; v269 bounded candidate. No natural C reachability
proof for failing injected RTL. Direct SI/DI integer views
only; HI->QI, nested SUBREG chains, memory-field consumers,
remaining reload/final cleanup and affected producer/cost
rebind remain open. No arithmetic DI qualification claim.
Manifest: pdp10-testkit/manifests/PDP6-GCC-EXPMED-SUBREG-BOUNDED-20261207-V269.json.
SHA256: f83c2b369814e88a72ca5f40170ae7871436b9557c341a69d86e812e112ae206.
source_complete=false, deployment_ready=false.

### Mechanism and limits

The generic extraction loop added the big-endian lowpart
offset independently of SUBREG_BYTE. The generic insertion
loop retained only the containing word number and discarded
the intra-word offset. Both assumptions are wrong for a
physical non-lowpart QI/HI view. For example, an unsigned
three-bit extraction at bit zero of the upper QI field of
a register originally selected POINT 3 at position 29
rather than the field ending at position 2.

Normalize direct bounded QI/HI SUBREGs of SI/DI registers
at entry to both functions. The absolute bit number is the
relative field bit number plus SUBREG_BYTE times BITS_PER_UNIT.
Select the original register, recompute word offset and
intra-word position, and use the register's size when the
original size was known. The existing generic field expansion
then performs the required physical access. No new pseudos,
stack slots or machine patterns are introduced by this
normalization. The generated code may naturally use existing
extraction and insertion instructions or shifts.

The main matrix covers 18 aligned views, two bounded field
positions/widths (3 and 5 bits), unsigned and signed reads
and writes, seven input pairs, and all 16 target/ABI/optimization
configurations. Each original guest stops at its first
failure; the 48 failures do not imply that every original
injected operation fails. Both models reproduce fail_id 3
for read/sign and 15 for write. The original matrix uses
equal DI words; the separate final DI matrix uses different
words with the same sign bit and checks the untouched word.
This is physical field semantics, not arithmetic 71-bit
qualification. The repair does not cover arbitrary nested
SUBREG chains or memory operands. Seven existing natural C
fixtures are recompiled and exact images and prior guest
outcomes retained. The final audit checks source/assembly/
object/map/image hashes and both models' logs, including
the original failures; no blanket rebind is claimed.

Private work: HOME/tmp/gcc-expmed-v269.LLOsErGH.
Compiler SHA256: 742644a2546d6201617d669cac090527f8b88f42a0a32e5cb88e08387cd9ba59.
