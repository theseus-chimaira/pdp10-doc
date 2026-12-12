# DSH bounded comparisons and native job fields V336/V337

Private V334 continuation, target 10240 image words. V336 uses signed
comparisons only on established nonnegative small domains: expanded
argv count <=24, proposed alias count <=56, arena top <=360 and
allocation <=24, admitted alias and wildcard lengths <=64, and
GETOPTS index initially 1..25 with bounded positional count.
Untrusted worker admission comparisons are unchanged.

| Variant | Image words |
| --- | ---: |
| V334 | 10540 |
| V336 argv | 10525 |
| V336 alias | 10523 |
| V336 getopts | 10536 |
| V336 glob | 10531 |
| V336 combined | 10495 |
| V337 combined | 10485 |

V336 changes only C. V337 deposits the status (8 bits), state (2)
and tty mode (4) fields of job->meta with GCC native extended asm.
The exact read/write memory operand and cc clobber are declared;
POINT addresses are compiler-generated, not hardcoded struct offsets.
KCC and portable builds retain the original mask/shift C operations.
Each setter becomes DPB/POPJ, with literal cost included in linked
size. No general bitfield lowering or new Policy verifier.

Exact setter extraction fixture: five old-word patterns, 512 new
values (including high-bit values), three updates each =7680
per native run. GCC Os/O2 and KCC on SIMH/AAP, six runs PASS.
Whole executor KCC TEXT V3348542 -> V3368508 -> V3378508,
DATA5 BSS18 unchanged; compile and assemble only. The minimal
profile remains GCC-only.

V336 combined12 probes PASS, BRK/VM12288/live0/SP12245.
Profile34 PASS then bg-source-wait-01 timeout, complete command
echoed, attribution unresolved; BRK/VM12288/live0/SP12005.
V337 combined12 and profile56 PASS, BRK/VM12288/live0,
SP12245/12005 respectively. No invalid
heap or stack-range diagnostics in these measured runs.
V337 image10485/TEXT9406/BSS763/reserve547/reclaimed1073/
initial12288. Exact DXR replay SHA256
a30fa67b8d23fe0eb2229e268fdfa49440ae22c7db81c9862cdd1220e4edc280.
Remaining245 words to10KW. Stack margin43 observed only.
No new limits, kernel, compiler, installation or merge.

Full stack depth, swap, post-init DATA reachability, allocation
refusal, intermittent WAIT/DCS stalls, full KCC and standard-111
remain unqualified. Research daimos-tools/research/p10super-v336-v337/.
Testkit tests/experiments/daimos-dsh-job-fields-20261211-v337.sh.
