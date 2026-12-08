## 2026-12-07: PDP-6 GCC bounded reload field address repair v273

Fix find_reloads_subreg_address in reload.c. Physical addresses
count words, SUBREG_BYTE counts C bytes. DI->SI byte offset 4
formerly selected word +4 instead of +1. Narrow QI/HI fields
of SI/DI memory equivalences formerly became plain narrow MEMs
with raw byte offsets as addresses. Preserve the field view
over the original MEM through address reload; the v266
post-reload field lowering handles eligible plain SETs.
Baseline 32 whole-word shapes / 16 deviations, 144 narrow
shapes / 144 deviations from the retained-field representation.
Final all 176 shapes pass. Strict actual helper-to-printer
matrix: 160 accepted cases, 1120 positive checks, four negative
model runs. Separate frozen v272 whole-word execution confirms
four wrong cells on both models (second-word read/write in
both ABIs); first-word controls pass. Final 20 fresh model
outcomes and 96 retained outcomes from 48 selected natural
C cells, all exact v272 image identity. Only reload.o differs
among 170 compiler objects. 625 compiled rows unchanged;
64 earlier target profile states retained. Two audits identical;
10 manifests, 5 manual tools registered.
No full historical restart, installation or commit.
v261 remains last integrated qualified compiler; v273 bounded
candidate. Synthetic active-reload probes, not a proof of
natural reachability or all intermediate reload paths. Narrow
native MEM, indexed address reloads, arbitrary PARALLELs,
paradoxical memory views and other final consumers remain open.
Volatile flag preservation and neighbor values checked; no
ordered memory-request or timing proof in this slice.
Next: review actual remaining reload/final consumers and
volatile/indexed requests, then scoped historical rebind.
Manifest: pdp10-testkit/manifests/PDP6-GCC-RELOAD-ADDRESS-BOUNDED-20261207-V273.json.
SHA256: c4d0536b94875116691e6c3a9a2ad748b8810213faa02cbf8e8a239b0091fc10.
source_complete=false, deployment_ready=false.

### Mechanism and qualification limits

The actual find_reloads_subreg_address helper previously added
SUBREG_BYTE directly to the containing MEM address and changed
its mode. The full second word of a DI object was consequently
addressed three words beyond its intended location. The fixed
PDP-10 branch uses adjust_address_nv with a physical word
displacement. For QI/HI views of SI/DI containers it preserves
the original MEM mode and wraps the address-reloaded object in
the original SUBREG. This keeps both the word selection and
the intra-word offset for eligible post-reload SET lowering.
No new pseudo, stack slot, or MD pattern is introduced by this
change. Other mode combinations have not been independently
qualified by this slice.

The structure probes execute the real helper while the reload
equivalence tables are live. They temporarily substitute a
synthetic pseudo memory equivalence, force replacement, check
that no new reload was allocated for the constant address, and
restore the original table slot. The original seed output is
unchanged. Whole-word cases cover both DI words, two addresses
and volatile/nonvolatile flags. The narrow matrix covers all
18 aligned SI/DI QI/HI fields, both volatility flags, and all
four target/ABI profiles. The 144 old narrow deviations are
structural, not 144 independently executed wrong results.

The execution probe calls the actual helper and existing
post-reload field pass, then strict recognition, constraints
and printer; it is not an end-to-end allocator injection.
Forty read/write field cases per profile, including whole SI
words, use constant physical addresses and volatile MEMs.
Both PDP-6 ABI variants execute seven input patterns per
case and compare all ACs, SP and eight adjacent memory words.
The original whole-word diagnostic matrix separately executes
all four read/write cases with isolated guest outcomes.
Second-word reads/writes reproduce fail_id 1 on both models.
The old address 030004 becomes 030001. Intentional negative
controls verify the result detector. The selected natural C
fixtures are recompiled and exact linked images reused.
Their passing results do not prove reachability of the
specific forced memory-equivalence path.

The audit verifies compiler/source/tool/archive identities,
actual structure logs, strict printer sequences, reconstructed
images and both simulator logs. Only reload.o changes; the
previous compiled machine table and profile dependencies are
unchanged. Address reloads requiring additional registers,
nontrivial elimination offsets, narrow native pointer roots,
and non-SET consumers need separate review. No general
semantic closure, full qualification or deployment claim.

Private work: HOME/tmp/gcc-reload-address-v273.ScYnhGWj.
Compiler SHA256: c4ceb60739b7cb309d9d3d13362259c7927cacd1916be34300f594373e76c93b.
