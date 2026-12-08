# GCC PDP-6 scalar addition coverage v313

Resume the incomplete original v300 coverage queue against the
unchanged private v301 compiler, not the failed v287 candidate.
Test pending dynamic codes 147 (*addsi3_nested_const) and 148
(*addsi3). Four base/PDP-6 native71/raw72 printer profiles,
116 rows per profile. All 464 recognize and print; no default
length underestimate, 96 conservative overestimates (tied
nested addition). Default length is not finalized branch length.

The ordinary addition matrix covers tied register sources,
immediate and literal constants, direct core operands and
in-place core additions with register or +/-1 operands. Nested
addition covers tied/disjoint accumulators including synthetic
AC0 cases, immediate boundaries, signed word boundaries and
word wrap. Independent modulo-2^36 result and preservation
oracles check all non-result ACs, SP and core data.

The first nested guest batches contained one malformed literal
per batch; the assembler correctly rejects it. Isolate those
rows and independently run every other row. Twelve isolated
assembler failures reproduce code 147 with both constants
equal to -2^35. The host sum -2^36 is not normalized before
operand printing, producing a TOOBIG marker in an ADD literal.
The same defect is observed in 24 printer cases across all four
profiles. Six natural C controls compile and assemble because
earlier constant folding avoids this RTL pattern. Natural
reachability is not established by this test.

52 successful guest groups, 104 fresh AAP/SIMH runs including
eight intended negative outcomes, 4400 positive vector/model
checks. Twelve isolated failed assembly groups block 120 input
vectors before emulator execution. Preserve the isolated failure
sources and logs; remove 48 redundant files from the original
grouped failures. No compiler repair in this test block.

Code 148 receives a bounded direct observation; symbolic,
packed-memory, ordered request, timing and other allocation
contexts remain open. Code 147 has a confirmed direct printer
defect and remains open, including natural reachability and
length/cost context. Both original queue IDs retained explicitly;
no global qualification or complete v300 run claimed.

Manifest PDP6-GCC-ADDITION-20261208-V313.json.
SHA256 7546df01733489981e2f16d1abf33b854d329355bfbf53d8ad9dbb1dc949f8f4.
Two manual test entries registered; 36 prior ownership issues.
No installation, commit, compiler source changes or KA10 work.
