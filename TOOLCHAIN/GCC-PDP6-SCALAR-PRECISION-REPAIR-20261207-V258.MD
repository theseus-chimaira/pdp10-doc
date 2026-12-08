# PDP-6 GCC scalar QI precision repair v258

## Defect and repair

Natural optimized loads of nonvolatile size(6), size(7) and size(8)
scalars combine an extension UNSPEC with a scalar QI MEM. Generated
codes 7 and 9 ignore the requested extension count: they always
emit MOVE followed by LSH 033 / ASH -033 or ANDI 0777. A narrow
store may write its dirty upper bits to the scalar word slot.
For the first failing natural fixture case, 040 octal in a signed
6-bit scalar must promote to -32, not +32. Old v252 produces the
same wrong result on both AAP and SIMH, failure ID 50, in all 12
O1/O2/Os combinations of base/PDP6 and native71/raw72.
Four old O0 cells pass. This is a C-level defect, not merely an
unreachable synthetically constructed RTL shape.

Fix pdp10.md codes 7/9 in place. The paradoxical SUBREG:SI of
MEM:QI supplies nine defined low bits; require extension count
27..35 (width 9..1). Sign extension uses the actual count in
LSH and its negation in ASH. Zero extension uses one low-bit
mask, printed by a guarded %M operand modifier. Keep one MOVE
and the original two-/three-word instruction templates; no
scratch register, extra RAM, extra load or new dynamic output
root. For the sign cost helper use the actual count, not fixed
27; zero cost remains the immediate logic bound. Non-scalar,
volatile price, and unsupported address contexts remain unpriced
as before. No calibrated timing claim.

Old cc1: 07e94c59a8589bc089b6f218e5aec012ddb28127d85f7c92cdc98d0600fe3864.
New cc1: df569e06336ce8baf504757dc04ac2ba9224b5959f8ca0c2dd1dc1b611ca236c.
Old sources retained in the private work directory. All 64
actual initialized compiler profiles and all 563 generated code
numbers unchanged. Only two MD definitions and compiled table
templates changed semantically; generated insn-extract.c,
insn-output.c and insn-recog.c differ. The two anonymous IDs
are mapped explicitly in the new ledger. pdp10.c changes only
the affected cost helper and mask printer. No compiler-wide
executable equivalence claim.

## Qualification

Fixture gcc-pdp6-scalar-precision-v258.c exercises signed and
unsigned 6/7/8/9-bit globals, ordinary/volatile stores and loads,
15 input words, independent masks and sign oracle. All 16 new
cells pass both models, 32 executions; 12 old cells fail on
both models and four pass (32 old executions). All artifacts
hash-bound with independent image/map reconstruction.
The old first-failure status confirms a natural signed mismatch;
the new complete fixture covers both signed and unsigned values.

576 valid strict printer/constraint cases and 80 rejected
invalid guard cases across four profiles. Counts 27..35,
direct/qualified frame-index addresses, ordinary/volatile
MEM, destination/index identity in the synthetic hard-register
domain. Reject selected negative, zero, too-wide, zero-width,
oversized and non-scalar operands. Independently decode all
machine words. For the supported priced indexed nonvolatile
forms, the sign delta is 150 ticks per extra shift bit; zero
cost unchanged. Direct numeric and volatile cases unpriced.
Exhaust all retained values for each width 1..9, two dirty
padding patterns, direct and destination/index alias placements
on both PDP6 ABI profiles. 32704 positive model checks /
448 model runs (72 intentional wrong-result controls). Check
all ACs, SP, memory and guard word. Mathematical bit mapping
shows arbitrary padding cannot affect the retained result.

924 prior natural C assemblies freshly recompiled byte-identical.
This does not substitute for the full internal producer, static,
archive or runtime rebind.

## Narrow/EA reviews and current ledger

Eight additional alternatives 6,16,214,215,368/0,368/1,369/0,
369/1 reviewed with the old compiler, 200 strict prints, 16800
positive model checks / 200 guest runs including 32 intentional
negative controls. Repeat actual strict printer with v258:
all 200 printer cases and objects byte-identical, rebind the
same 200 retained guest outcomes. Exact source-tree offset and
destination bit mappings. SI-to-HI/QI register SETs define
their low bits; the remaining physical bits are checked
against the instruction's actual behavior, not claimed as
a defined extension. Address UNSPEC proof bounded to direct,
register and local indexed numeric EA modulo 2^18; no new
symbolic/indirect relocation or general producer claim.

Code425 high-half SUBREG was accepted first by general MOVHI
(code50) in a synthetic recognizer probe. Leave 425/426 open
pending producer/reload analysis; no natural failing C case
established for these. Other pending narrow and scalar store
patterns remain separate, especially 11/13/14/32/51/52/66/427.

86/283 groups have bounded semantic review history, including
10 newly current paths. 197 original groups / 199 current
paths are not reviewed; 76 earlier reviewed paths require
current-compiler rebind (275 current paths pending overall).
All 379 historical candidate discoveries retained; ten current
witnesses, 369 retained witnesses require current rebind.
Static, runtime/archive, internal provenance and timing
qualification flags deliberately reset. 121 dynamic and 104
lowering roots remain. G6/G7 and live DAS/KCC open.

Test development corrections: general MOVHI recognition took
precedence over the attempted code425 probe, excluded from
closure; initial QI free-index address was outside the legal
operand domain; use qualified frame index. Multi-instruction
guest fixture initially passed a list where a sequence string
was required. Final audit corrected exact generated template
tab formatting and reconstructed GDB row ordering. No failed
test counted as success. Final audit twice byte-identical.

Next: current v258 rebind, prioritizing precision-related
price/producer evidence, then remaining narrow layout and
store/subreg contracts. No installation or commit.
Work: /home/theseus/tmp/gcc-narrow-v258.0cFpkLJQ.
Manifest: PDP6-GCC-SCALAR-PRECISION-REPAIR-FINAL-20261207-V258.json.
SHA256: 7c698a25790285daf384b758f88da22253c6e0b57712e107af36f45c847bb9f3.
Six newly registered tools, eight reports published.
source_complete=false, deployment_ready=false.
