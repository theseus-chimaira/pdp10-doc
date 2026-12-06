# GCC PDP-6 DARC index semantics and bounded G3 closure (v163)

## Correctness

A selected DARC index entry must name an exported definition
in the selected member. Previously an incorrect entry could
load a member without that definition, and another import could
later extract the actual defining member. This accepted the
invalid index and introduced an unwanted member into the image.
The host checks the selected object's definitions before adding
it. The resident linker checks the newly resolved definition
after adding the member; add_object does not change local names.
An already loaded member selected for an unresolved name is
an inconsistent index, not a successful no-op. Extraction remains
lazy. Duplicate index definitions preserve first-match order;
unused entries need not be resolved. No new persistent allocation.

## Qualification

12 host selected-index cases, 48 resident candidate cases, normal
and short reads and optimized/unoptimized PDP-6 builds. Four old
host incorrect acceptances reproduced. Valid first-match ordering
and lazy unused-index controls pass.

Complete historical v158 resident matrix replayed on v163:
80 configurations, two read modes, two optimization modes,
320 candidate cases. Split into four independent bounded groups;
no reduction in coverage. Previous host reference matrix also
replayed (124 configurations).

Native DARC writer: 16 complete small archive-output cases
and 24 large sparse-input preflight cases pass. Large cases
verify whether the real writer reaches output OPEN, deliberately
intercepted by the mock. They do not execute full large-payload
copying or filesystem allocation. Old writer guards reproduced
as missing before OPEN. Initial writer harness link failures
were missing mock console routines, not target writer failures;
corrected harness passes all four old/new optimized/unoptimized
builds. Normal and short reads covered.

All previous linker and archive regression suites pass. 1398
prior linked images, 72 GCC objects, 20 archive hashes unchanged.
The 263-member archive rebuild evidence is inherited by unchanged
DARC writer/source identities, not claimed as a fresh archive
reconstruction. Both architecture archive suites: 80 positive
cases, 40 negative links. Two identical integration ledgers.

Native DLINK: 7210 image words (+7), BSS unchanged 2803,
estimated process 11037 with assumed 1024-word stack. Native
DARC and OBJDUMP remain 3208/557 and 3610/45 image/BSS words.
All three native images rebuild byte-identically.

## Final G3 inventory

15 source families, seven relocation kind numbers, 20 replay
report identities, 11 suite logs, 47 optimizer functions and
22 rewrite families reconciled. The 201 fixture objects, 72 GCC
objects, and 263 shipped member instances (150 distinct member
objects) are unchanged; 11916 observed relocations. Original
v161 malformed count and length probes now reject, with the
valid image unchanged. Two byte-identical final inventory
manifests, with current source anchors and exact replay identities.

G3 is closed for the bounded compiler-facing host encoding,
optimization, relocation and selected-member contract. This
does not assert complete arbitrary assembly grammar, exhaustive
unselected member semantics, native DAS self-host execution,
booted-system acceptance, or physical timing. ADDR30/P10X and
other explicitly unsupported modes remain outside the scope.
No full G2/G5 semantic/pricing closure implied.

G4 now proceeds from the exact 20-archive member inventory to
build-input, decoded instruction family and semantic evidence
for each instance, deduplicating only proven identical objects
or reviewed equivalent families. G5-G7 remain open.
DAS size work deferred. No production install or commit.
source_complete=false, deployment_ready=false.

Evidence: HOME/tmp/gcc-task-g3-darc-index-v163.cOw3KFE6.
Rebase: PDP6-GCC-DARC-INDEX-REBASE-20261205-V163.json.
Final inventory: PDP6-GCC-RELOCATION-INVENTORY-FINAL-20261205-V163.json.
SHA256: 188f6308543404aa7ca28caecc031b2d06864da212f2453b15c7726c04002a7b.
