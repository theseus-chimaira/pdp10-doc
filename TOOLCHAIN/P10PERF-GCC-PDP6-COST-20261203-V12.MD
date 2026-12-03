# GCC PDP-6 execution-price adapter v12: BLT length pricing

GCC commit b5271fd4; testkit commit 69356b25. Follows v11.

The Type 166/161C/162 noninterleaved core model has two 4700-tick
core cycles per copied word. With ordinary core source and destination,
direct or single-index final E, and no interrupts, wrap or AC aliases,
the BLT instruction estimate is 9400*N + overhead. The minimum
overhead is 1880 ticks and the conservative maximum is 3485. The
first core read accepts at 4950..5130; subsequent core requests
arrive before bank release, including worst-case carry and paired
increment propagation. The final write and compare/increment tail
determines the remaining latency. The generated envelope is checked
against 822 direct or unit-indexed core transfer reference cases;
the generator also replays both complete transfer manifests. No
new guest calibration samples are claimed. Setup is separate from
the BLT instruction cost. Direct MOVEI and HRLI prices are 3971 and
4451; SETZM is 8216 ticks.

The aligned builtin memop expander now uses the model for two
limited choices instead of relying solely on a fixed three-word
threshold. Three direct-symbol copy words can use BLT when its
upper estimate beats six scalar instructions, while also reducing
code from six to three words. Four ordinary aligned zero-fill words
can use four SETZM instructions when their conservative estimate
beats the lower BLT estimate including seed and setup. This does
not increase the instruction budget. Other lengths, nonzero fills,
unknown address forms, overlap handling, generic block operations,
size optimization and other CPU profiles retain prior policy.
The native speed policy is active at O0 as well as O1/O2. Static
offset expressions can take a different byte-pointer or library
path before this selector; that path is not repriced here.

The two registered semantic fixtures gcc-pdp6-blt-price-v12.c and
gcc-pdp6-blt-direct-v12.c check threshold-adjacent copies, clears,
nonzero fills, a byte tail and adjacent words. The direct-symbol
fixture demonstrates the three-word BLT and four-SETZM choices;
the pointer fixture demonstrates the four-SETZM choice. The focused
cross-profile comparison of the pointer/offset fixture has eleven
identical unaffected O2/Os pairs across the six CPU profiles.
Both compilers pass 780 profiled cells plus eight profiled cells
in the separate direct-symbol fixture (788 total). Matching oracle,
runtime archive and timing model identities were checked per pair.

| Metric | Baseline v11 | Candidate v12 |
| --- | ---: | ---: |
| Semantic passes | 788 | 788 |
| Summed resident words | 865589 | 865576 |
| Object words | 404769 | 404756 |
| Logical ticks | 27826912341 | 27826774901 |
| Instruction intervals | 3975887 | 3975875 |

Six cells improve in execution ticks, four also improve in size,
and none regress. The native O2 direct-symbol fixture saves three
resident/object words and 25927 ticks; the O2 pointer/offset
fixture saves 12038 ticks with identical size. The 780-cell timing
audit observes 139 numeric opcodes and no unpriced intervals;
the separate eight-cell audit observes 27 opcodes and no unpriced
intervals. Script ownership: 691 scripts, zero issues.

Evidence: HOME/tmp/gcc-pdp6-blt-v12.5lJgQuCg.
Baseline cc1 SHA256:
c1ca49858d02382354bc5e8dfbe19a8034d6c54e58d85796002676b0146f5f32
Candidate cc1 SHA256:
e64da0ba9aa4b07206b056b590108e1883e5758157cc4c45f3941aa24920149b

Private builds share the preexisting native arithmetic correctness
edits; installed compiler and emulators are unchanged. The model
does not yet price every BLT caller, arbitrary addresses, fast-AC
transfer paths, interruptions or overlapping memory-system variants.
Remaining work includes the exceptional and metadata-dependent byte
forms, wide-operation gaps noted in v11, complete reachability and
clean-only validation. The strict deployment gate remains open.
