# GCC PDP-6 execution-price adapter v17: generic aggregate clears

GCC commit a9297632; testkit commit 204d101e. Follows v16.

The generic whole-word BLT clear expander now uses the existing
Type 166 small-block policy for ordinary direct or indexed addresses.
It emits scalar clears for profitable blocks of two through four
words. This extends the v12 aligned builtin policy to ordinary
aggregate initialization. Larger blocks and unsupported address
forms retain the original lowering. The speed-dependent selection
does not change other processor profiles or size optimization.

The generic clear expander also rejects negative lengths and handles
a single-word clear without propagating it with BLT. A BLT transfers
at least one word even when the initial destination is past the end;
the seed alone suffices for a one-word clear. This latent problem was
found by inspecting the expander; ordinary single-word initialization
already avoided the affected path in the baseline fixture.

## Validation

The new testkit fixture gcc-pdp6-blt-general-v17.c exercises zero
initialization of one- through five-word aggregates and ordinary
three- and four-word aggregate assignments. Noninlined checks keep
the initialized memory observable. Both private compilers pass all
856 profiled AAP semantic cells, including eight new fixture cells.
Eleven unaffected cross-profile O2/Os assembly comparisons agree.

| Metric | Baseline v16 | Candidate v17 |
| --- | ---: | ---: |
| Semantic passes | 856 | 856 |
| Resident words | 923333 | 923322 |
| Object words | 425497 | 425486 |
| Logical ticks | 28148513709 | 28148380124 |
| Instruction intervals | 4018934 | 4018923 |

Three cells improve, none regress. The native O0 fixture saves nine
resident words and 81517 ticks; O1 saves one word and 25814 ticks;
O2 saves one word and 26254 ticks. The O2 three-word clear changes
from MOVEI/HRLI/SETZM/BLT to three SETZM instructions. The four-word
clear uses four SETZM instructions rather than setup and BLT, with
unchanged instruction count. The five-word clear retains BLT. Dynamic
timing coverage is 142 opcodes, zero unpriced intervals. The script
ownership audit passes (694 scripts, zero issues).

Evidence: HOME/tmp/gcc-pdp6-blt-general-v17.JdxlxLJG.
Baseline cc1 SHA256:
d54957799f3bb3c8dc529a6e6030706247e10d74ded3f6072eeb360d800cce19
Candidate cc1 SHA256:
ed336cebeeba8ab6718242faf7b38f5601e5752bdfde9cec3cd5103e13b98b90

Both private builds share the preexisting native arithmetic changes,
excluded from this commit. No additional direct calibration samples
were generated. Generic block copy, overlap-safe structure return and
callee-save BLT callers were inspected, but their existing policy was
not changed. Mixed fast-AC/core transfers require a separate cost
comparison from core-to-core BLT. Further work includes these remaining
BLT callers, exceptional instruction forms, targeted byte-cost and
optimizer-consumption validation, full source/assembler/runtime
reachability, clean-only validation and deployment. The installed
compiler remains unchanged and the strict deployment gate is open.
