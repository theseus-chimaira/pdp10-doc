# PDP-6 GCC static count template contexts (G2/G5, v235)

## Exact bounded emitter and machine contexts

Use unchanged v233 cc1 and retained V8 DAS. Of 382 static alternatives,
51 are single-word ASH/ROT/LSH/ASHC/ROTC/LSHC/FSC templates. Nine had
natural witnesses in v233; 42 did not. Use actual compiled generated
insn_data and get_insn_template with selected alternatives, then call
the actual output_asm_insn / pdp10_print_operand in an isolated stream.
Supply hard RTL operands with actual predicate checks and K constraint
checks, respect x!=0, tied AC fields and ABI guards. The unused DF
comparison constant operand of *sltdf is deliberately not constructed;
this is a printer check, not a proof of comparison RTL semantics.
All four regular seed compilations retain exact unannotated assembly.

867 cases each for base/PDP6 71-bit, 1042 each for base/PDP6 72-bit:
3818 actual printer outputs. Direct K counts, N negation, V/Y canonical
rotation, index-only, indexed displacement, one-hop count memory and
fixed counts. Include K endpoints, selected count/register aliases and
physical AC pair overlaps. Independently encode every 36-bit word;
DAS DOBJ text matches exactly, no relocations or DATA. No new claim
about the semantics of out-of-range C shifts or arbitrary rotate RTL.
The I/X-clear count word and disjoint indirect pointer are required;
complex pointer chains and arbitrary full memory counts remain open.

Execute all 3818 concrete printer words on the isolated AAP harness.
Add 12800 missing one-hop shift count cases for ASH, ROT, LSH, ASHC,
LSHC: all 512 signed count classes, selected core/fast pointers,
index and result aliases. Independent word and sticky flag oracle,
full fast AC state, pointer and next PC checked. Timing uses the
unchanged EA model and 4650/5550 + 75*abs(count), or FSC 4851, plus
EA path cost. 16618 intervals pass; repeat samples and DOBJ objects
byte-identical. Four sample rejection controls and five encoding
field comparison controls pass. No new guest program execution.

## Evidence boundaries and tool identity

First invocation refused KCC symlink drift. The prior private prefix
follows the separately updated shared KCC installation; historical
binary SHA256 40b45efa3df376f79cdd03e169d6aea8ee72387c64aec599bc0d5870092da328.
Observed current SHA256 f0e9f205a6718cb41b9765d9d7f73bc3130d3d2407156078fffd7f785539c459.
Do not requalify it. Create a versioned probe prefix with real copied
required binaries and archives, no KCC. All eleven retained non-KCC
tool identities and all 20 archives exact; original full prefix and
qualification remain unchanged. Current tool inventory gate false.
Exact previous KCC executable was not recovered in the bounded search.
DAS V8 and DSH snapshots retained, current source drift recorded.

Initial full GDB printer run wrote the correct probe output but
failed to restore a lazily evaluated global stream pointer. The
observer saved the scalar pointer and alternative values explicitly;
all four corrected runs exit normally, original seed outputs exact.
Prior probe output matches corrected output, but the failed run is
not a second successful compiler run. No compiler bug inferred.

## Remaining source closure

94 natural static witnesses, 42 new synthetic printer/machine witnesses,
241 still without either, four zero-output and one split-only template.
These are bounded output witnesses only; the 283 prior source-context
review obligations still require semantic/RTL and complete operand
context reconciliation. Do not equate machine instruction coverage with
source reachability. Current 2254 observed-form ledger remains separate;
121 dynamic and 104 lowering roots remain open. No new compiler change,
production installation or full cross-CPU sweep.
source_complete=false, deployment_ready=false.

## Reproduction

Registered tools/audit-gcc-pdp6-count-context-v235.py. Work:
/home/theseus/tmp/gcc-count-context-v235.A0t2fklJ. Probe prefix: prefix-v235. Previous prefix and
compiler build are those of v234. Successful run-r3-v235, repeated
machine samples and four reassemblies in repeat-v235. The audit takes
--prefix, --previous-prefix, --build-gcc, --work, --output and --jobs.
Deterministic compressed vectors and samples are included in manifests.
Final manifest: PDP6-GCC-COUNT-CONTEXT-FINAL-20261206-V235.json.
SHA256: 0c07ce56300de8b7269a7868cd58764631b409dcadff232b1514da2953ccf458.
