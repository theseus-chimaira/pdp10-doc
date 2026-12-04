# PDP-6 GCC exceptional RTL and bounded reachability audit v45

GCC e18708cc; testkit b3189392. Continues native integration v44.
The cost model now prices explicit SI register pointer shifts with
signed K-immediate counts, using the existing Type 166 raw effective
count model. Right shifts negate the count before checking its range.
Nested cancellation patterns remain context-dependent. UNSPEC_MUL71
with two sign-extended SI operands represents a single hardware MUL,
not general C DI multiplication: use the existing Booth-transition
price minus the scalar low-word correction and one copy allowance.
Guarded memory forms include their request-aware EA overhead. No
machine pattern, target runtime storage or size policy changes.
The targeted direct cc1 O2 GDB probes of widened multiply, multiply
and pointer-array fixtures did not encounter positive natural calls
of the new handler. The byte-pointer-difference direct cc1 probe was
not a valid preprocessed input and is excluded from that instrumentation
claim; the ordinary semantic sweep uses the proper driver. Estimates
are template-derived, not proven optimization gains.

## Reviewed domains

The new manifests/PDP6-GCC-REACHABILITY-20261204-V3.json binds 56 current
source hashes and classifies every declared UNSPEC and VUNSPEC in the
machine description: 16 bounded, seven context-dependent, eight later
CPU exclusions, one unused declaration (UNSPEC_ASH71). The new v8
checker requires exact agreement of declared names and review entries.
This classification does not establish that all operand forms have an
accurate expression price. ADDRESS_COST and BRANCH_COST remain generic
heuristics, unsupported compound expressions retain fallback, and
block, stack and branch lowering remain context-specific. A stale or
incomplete ledger fails rather than silently accepting new declarations.

## Bounded instruction and runtime audit

The checker regenerates the source/assembly inventory, revalidates the
finite timing manifests and special formulas, checks successful complete
profiles and independently replays the actual linked DOBJ/DARC inputs.

| Check | Result |
| --- | ---: |
| GCC lexical candidates | 236 |
| Generated mnemonic names | 144 |
| Eligible mnemonic cases / distinct numeric opcodes | 221 / 220 |
| Ordinary fixed forms sampled | 1324/1324 |
| Special formula-validated mnemonic cases | 32 |
| Sample-only special cases | 0 |
| Complete observed semantic configurations | 928/928 |
| Observed numeric opcodes | 150 |
| Observed instruction intervals | 4493020 |
| Unpriced intervals | 0 |
| Exact link maps and DXR images reconstructed | 928/928 |

Executed numeric opcodes outside eligible lexical names are 345 and
346 (304 special formula samples each), and 616 (eight fixed forms,
36 samples). All known reviewed DAS rewrite opcodes have samples.
Native libgcc extracts 13 of 56 members and libc zero of 13 in this
suite, which uses explicit support objects. This is not exhaustive
archive execution; separate v30-v43 native/raw runtime evidence covers
additional members. Text literals and table words are not instructions
merely because their high bits resemble opcodes. Dynamic assembler
rewrite closure and all potential instruction/operand reachability
are not established.

## Regression and evidence

All 928 native/base AAP cells have identical assembly, DXR hashes and
reconciled timing totals to v44. No additional size or speed gain.
Raw arithmetic 20/20 (3400 checks/configuration) and raw constant
arithmetic 20/20 (980 checks/configuration) pass. Test ownership 720,
zero issues. The candidate uses the unchanged v44 clean-build archives
and a privately rebuilt cc1. The audit started before the first sweep
completed correctly failed its incomplete inventory check; it was rerun
on completed artifacts. Missing UNSPEC classification negative control
returns 2 without a report. Report-only completed audit returns 0;
strict mode writes the bounded report and returns 1. The latter is a
conservative explicit deployment gate, not a fully automated proof of
all remaining requirements.

Evidence HOME/tmp/gcc-pdp6-reachability-v45.bQc7rM6F, including final
candidate-v45-aap-v1, audit-strict-v45.json, comparison-v45.txt,
raw regression logs and GDB probes.

cc1 SHA256:
cf21e9d0746d770076c32a30c52a5ed11665d458f9696fc399fd7255df33b020
Review SHA256:
19f3f510664ff327ba3b84863b4084fc3b826dbab1c33430ce5c84514497fed0
Strict report SHA256:
91fe0ff3cf89aa6ee308b4a952ddc6bd39605fa7e34298747f54570dcc4e60f8

## Remaining gate

Run comprehensive compiler matrix and supported-option validation,
including optional raw standalone runtime qualification. Complete
installation checks and retain explicit limits of dynamic reachability,
exceptional operand and alias coverage, raw IDIV emulator discrepancy
and physical hardware verification. No production installation or push.
Unrelated changes preserved. Deployment NOT READY.
