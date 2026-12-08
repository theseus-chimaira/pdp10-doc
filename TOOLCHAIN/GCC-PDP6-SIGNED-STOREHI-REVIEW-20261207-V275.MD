## 2026-12-07: PDP-6 GCC original G2 signed/store HI review v275

Continue original G2 queue: *sloadhi_1, *sloadhi_2, storehi
(original and current codes 78,79,80). Correct length attributes
without altering printer bodies. Local signed aligned dynamic
register/slot path 80 words, constant logical path 71 words;
low-alignment signed register path 19 words, slot path 21,
constant logical path 14. Dynamic store 75 words, constant
logical store 67. Native constant cases retain exact short
lengths. Length counts inline instructions including alternatives,
not literal pool words or execution time. All 720 strict length
cases pass; 456 original deviations. All emitted sequences
byte-identical. Baseline harness initially used a nonexistent
GDB alignment symbol and then expected the wrong root for
24 stack cells; corrected harness on frozen v274 before any
compiler change. No compiler error inferred from those runs.
28 new guest cells on both models: 608 positive checks,
12 intentional negative model runs, 56 total model outcomes.
Native signed 18-bit reads and native/logical stores, register
alias/disjoint and selected core pointer slots; compare all
ACs, SP and surrounding words. No ordered memory request
proof or per-path timing claim. All 48 natural C cells exact
v274 image identity, 96 retained model outcomes. 625 compiled
rows unchanged except anonymous MD source line names; previous
64 target profile states retained. Final audit passed;
7 manifests, 4 tools registered.
Original dynamic context queue: five bounded reviews total,
116 not yet reviewed (from 119 at v274). Other original queues:
197 semantic groups unreviewed, 104 lowering roots pending.
Residual signed logical/exact-width cases beyond natural
fixtures, additional address classes, request/timing evidence
and full producer rebind remain open. No full qualification
or deployment claim. No installation or commit.
v261 remains last integrated qualified compiler; v275 bounded
candidate. Continue original context queue, grouping related
roots; no standalone SUBREG search or formal verification.
Manifest: pdp10-testkit/manifests/PDP6-GCC-SIGNED-STOREHI-BOUNDED-20261207-V275.json.
SHA256: 53253527789d5a324fb751fcfc6a9c26db0b04afd804591f437507246bae1c8d.
source_complete=false, deployment_ready=false.

### Mechanism and qualification limits

Add pdp10_signed_storehi_length for the signed and store
patterns. Dynamic signed aligned and store paths are
currently unrolled; low-alignment signed loads reuse the
unsigned helper and append HRRE. The new function describes
the existing output, not a new code-generation optimization.
Native constants and direct paths retain their existing
behavior. Extended addressing retains the former attribute
values and is not qualified here. The tested matrix includes
register, indexed slot, indirect slot, stack, PRE_INC and
constant forms with volatile and nonvolatile flags. The
first harness could not resolve the macro-backed alignment
table symbol; the corrected harness uses cfun->emit and
restores the saved state. Actual stack alignment selects
code 78. All baseline matrices completed before changing
compiler sources.

The final execution grid selects native 18-bit signed
loads and native 16/18-bit and logical 16-bit stream stores
from the actual strict printer output. Both integer ABI
variants run on AAP and SIMH. The test verifies defined
results, preserved accumulators, stack pointer and target/
neighbor words; negative controls exercise the result
detector. No artificial sign expectation is imposed on
unqualified exact-width logical signed fields. The natural
fixtures exercise existing signed exact16 producer paths
and native narrow pointer operations. Prior identical images
are reused; no global historical rebind. The long store
sequence remains a potential code-size optimization, not
a semantic failure established by this slice.

The final audit reconstructs the new guest images, checks
both model logs and independent oracles, and binds prior
natural outputs by exact file identity. Generated output
and extract bodies are unchanged modulo source-line names.
All 625 compiled rows retain their identity modulo those
names. Bounded root reviews are recorded as an overlay
on the immutable v230 inventory, not as full closure.

Private work: HOME/tmp/gcc-signed-storehi-v275.I4ngDAyt.
Compiler SHA256: 806e8bf90c0ad5272c9f90928c8dec34eb4c1bb18f38a384eb2fcc165944d731.
