# GCC PDP-6 non-MD writer classification and numeric printer (G2.3, v135)

2026-12-04. Private compiler candidate. The original non-MD source-site
queue is now reconciled; full generic RTL reachability remains open.

## Common numeric printer

pdp10_print_number constructed a mask by shifting a signed host -1.
This is undefined behavior in C. Construct the high mask and input
value in unsigned HOST_WIDE_INT, check the discarded high bits and
retain the target field before converting back. The normal caller
domain is at most 36 target bits. No change to instruction templates,
integer representation, or target arithmetic is intended. No new
supported C miscompilation was demonstrated; this removes source-level
host undefined behavior.

## Original writer queue

All 147 direct output and 254 stream-writer call sites from v123 are
reconciled by exact ordered call arguments. Locations are refreshed
without losing original ordinals. Actual preprocessing of the bare
GAS-configured build establishes inactive conditional code and
active macro overrides. A source-site disposition is not an execution
count or distinct opcode count.

| Disposition | Sites |
| --- | ---: |
| Previously reviewed MD helper bodies | 152 |
| Preprocessor-excluded | 94 |
| Extended-domain excluded | 9 |
| Other code model excluded | 4 |
| Overridden macro excluded | 2 |
| Operand/opcode printer fragments | 65 |
| Data or relocation output | 30 |
| Assembler directive | 21 |
| Host diagnostic | 14 |
| Invalid-output marker | 1 |
| CDI word move/store sinks | 2 |
| Local nested direct-entry instruction | 1 |
| Local executable trampoline words | 2 |
| Generic profiling stack macros | 2 |
| Formatting | 2 |
| Total | 401 |

The 24 prior bitfield, arithmetic and control helper bodies match
their earlier reviewed bodies exactly. Do not double count their
sinks as new output families. Ten additional symbol/address wrapper
sites (output_addr_const and assemble_name) are separate from the
original queue; four are inactive MACRO-only paths. Operand printers
can change addressing or opcode suffixes, so the classification
does not close the printer-domain or DAS relocation audit. The
TOOBIG marker represents invalid assembly output, not an instruction.

## Executable data and generic dispatch

The eight existing CDI subregister MD roots reach two C output
sinks, MOVE and MOVEM, selecting a word of the physical register
group through the subregister byte offset. No new opcode family.

Local nested functions have a distinct direct-entry MOVE 0,014.
Their two-word trampoline template consists of MOVEI 0,0 and
JRST 0. varasm assembles the template once in read-only data;
expand_function_end copies the aligned two-word template, then
INITIALIZE_TRAMPOLINE patches the right halves for context and
function entry+1 using HRR. This is executable data, not an ordinary
MD output occurrence. Preserve the previously qualified AC14
save/restore convention. Larger-model template alternatives are
outside the supported local model.

Pin 11 generic entry bodies: final_scan_insn, get_insn_template,
output_asm_insn, output_operand, final_start_function,
final_end_function, profile_function, assemble_integer,
assemble_trampoline_template, trampoline_address and
expand_function_end. Ordinary final output dispatches the generated
single/multi/function template through the target printers. The
prologue/epilogue hooks can output instructions outside RTL, while
integer output dispatches through targetm.asm_out.integer. Generic
profiling save/restore uses actual SP PUSH/POP; the target profiler
hook is empty and profiling execution is not newly qualified.

## Replay and rebase

Seven existing fixtures: pdp10-nested-trampoline-call-v1,
pdp10-nested-closure-calls-v1, gcc-trampoline-preserve-v60r (including
its independent assembly caller), gcc-static-label-diff-v61c,
global_packed_init_copy_more, pdp10-large-index-relocation-v1 and
gcc-wide-literal-words-v1. Base/native166, both ABIs, O0/O2/Os,
both PDP-6 models. All 84 compiler cells produce byte-identical
assembly and DOBJ objects compared with v134. 168/168 guest checks
PASS. The emitted assembly contains 36 local trampoline templates,
84 nested direct-entry MOVE instructions and 96 symbolic BYTE
directives. These are compiled occurrences, not dynamic counts.
All 20 target archives byte-identical. No sampled target size or
instruction sequence regression. The private test prefix retains the
native71 libc alias already used in v132-v134.

All 570 MD definitions and 565 generated rows remain identical;
64/64 actual profile states identical. Generated emit/output/code
table hashes unchanged. 580/580 output paths and 103/103 lowering
roots mapped. Two writer inventory generations byte-identical;
omitted-site and duplicate-site negative controls rejected. Ownership
audit 788 scripts, zero issues.

Tools in pdp10-testkit/tools: inventory-gcc-pdp6-writers-v135.py and
test-gcc-pdp6-writers-v135.py. Manifests in pdp10-testkit/manifests:

* PDP6-GCC-MD-INVENTORY-20261204-V135.json
* PDP6-GCC-WRITERS-20261204-V135.json
* PDP6-GCC-WRITERS-REPLAY-20261204-V135.json

MD SHA256: 2cfcb4137945bea8d4ac97cc3096b54403b47186ede0c145f15e1c98881f3e6c.
Writer SHA256: df01f57796d21e72cf174d7bf417727f8b8a7609a00ffec8230d015fcd0421b7.
Replay SHA256: b1d73881ac5c1280dde70b38b09dbf4535855d78dea022d0451ee4003a951f36.
cc1 SHA256: 63f81d4865ce7f77ceebaa0f283c1727b17225ef7cd8be2a17b5864f6da450c6.
Evidence: HOME/tmp/gcc-task-writers-v135.GY4Ks9Ys.

The original lexical writer queue is classified. G2.3 remains open
for generic optab/RTL fallback, reload/final reachability and prior
semantic obligations. G3-G7 remain open. Earlier runtime evidence
is historical where not replayed. source_complete=false,
deployment_ready=false. No production installation, commit or
DAIMOS source change.
