# DSH flat lexer and shared parse allocation (V63)

Completed private architecture experiment. V54 remains the accepted
production baseline; the minimal chained initial target is 10240
words including stack and load origin.

## Representation and ownership

The lexer emits a consecutive stream of actual-length packed records
with no token pointer table. Count-only and fill modes retain the
same lexer decisions. Appending a source line extends the packed
payload without moving its existing prefix when heap growth succeeds.
The script collector scans the newly appended records for nesting
depth. The parser advances a cursor by the consumed record's length,
preserving the original token ordinal for diagnostics.

The V62 postfix representation, worker version and validator remain
unchanged. The parser reserves capacity for at most the allowed
number of new node headers. When the input allocation can grow by
that number of words, shift the input right by the reserve, then
emit the output from the allocation's start. For trusted lexer input,
emitted operand words cannot exceed consumed input words, and
emitted headers cannot exceed the reserved header count. Every
consumption advances the cursor before any output write. Forward
record copies therefore cannot destroy unread records. The native
record-copy BLT direction is appropriate for this overlap.

A SIMPLE's last input and output redirects must survive until its
arguments have been emitted. Copy each redirect immediately into
one of two 16-word scratch slots in the existing 48-word input/RUN
union, not into new static or stack arrays. The input line is dead
after lexing; there is no recursive SIMPLE parser or nested execution
while this scratch is live. Joined substitution is still parsed as
a simple worker command, not recursively executed during parsing.
The final redirect order and sticky append flag are unchanged.

If existing heap fragmentation prevents in-place growth, allocate a
separate output body and use the exact same parser. The collector
then releases the original input. The shared-allocation path
detaches the input owner from the script before clearing its state.
Both paths trim the output to its exact length and release it after
execution or parse failure. Allocation refusal before parsing
retains the input owner, allowing normal caller cleanup. The private
experiment uses the existing script.tokens field as an opaque
allocation owner, never as an array of pointers. Production
integration must retype/rename that field in the shared header and
recompile its users. No public binary format or kernel ABI changes.

## Measurements

Matched private GCC v260 and DAS; freshly built V54 minimal and
standard control DXRs match their retained accepted images exactly.

| Component | V62 | V63 |
|---|---:|---:|
| Standalone parser TEXT | 1623 | 1610 |
| SIMPLE local parser frame | 31 | 29 |
| Executor TEXT | 5659 | 5629 |
| Executor DATA/BSS | 7/15 | 7/15 |
| Pinned lexer/parser TEXT | 2036 | 2001 |
| Parser window | 2039 | 2004 |
| Initial chained minimal words | 11834 | 11769 |

V63 standalone lexer TEXT 345; combined overlay -35 words.
V63 minimal DXR image 020464 octal, BSS 004265, stack and origin
02020. Initial -65 vs V62 and -256 vs V54, deficit 1529 to
10240. Standard-111 DXR image 027474, BSS 000360, initial
13372 (V54 13619, V60 13560). Both minimal overlay manifests
verify. No further rounded initial page reduction (12288).

Host ownership fixture uses the actual generated collector and
script execution functions, a guarded logical-extent allocator
mock, and an independent indexed V62 body comparison. It forces
grow success and refusal, allocation failure and syntax-error
cleanup. Results include two-word allocator headers:

| Input | Shared peak | Forced separate peak | Exact body |
|---|---:|---:|---:|
| Long redirect and arguments | 47 | 84 | 35 |
| 31-token multiline | 212 | 408 | 196 |
| Repeated redirects/substitution | 40 | 64 | 11 |

For the multiline case V62 calculation is 31 token pointers +
194 input words + 210 output reserve + 4 header words = 439.
V63 shared is 194 + 16 reserved node words + 2 header words = 212.
Thus 227 fewer temporary allocated words in the successful
shared path (52 percent). The forced separate path is still 31
words smaller by removing the index. These are isolated extent
measurements/calculations, not a global guest VM high-water bound.
Real allocator fragmentation and retained outer scopes still matter.

| Observed parent metric | V54 | V62 | V63 |
|---|---:|---:|---:|
| Wide BRK peak | 13064 | 13105 | 13018 |
| Wide VM peak | 13312 | 13312 | 13312 |
| Wide SP max | 11595 | 11595 | 11598 |
| Nested BRK peak | 13016 | 12897 | 12840 |
| Nested VM peak | 13312 | 13312 | 13312 |
| Nested SP max | 12088 | 12097 | 12106 |
| Nested stack reserve | 200 | 191 | 182 |

Fresh matched V62 wide control and V63 wide/nested runs;
V54/V62 nested evidence retained. Wide BRK -87 vs V62, nested
BRK -57. Two wide worker instruction counts sum 114474 vs
114891 V62 (-417, about 0.36 percent); no elapsed-time claim.
Exact v34 startup-only I/O passes all three observed sessions:
V63 parent 2869 words/29 READ, workers 2435/23, -35 words vs
V62, same reads and no reload. Standard PS reports 15360 words,
not a standard profile high-water measurement.

## Qualification

Host differential compares real flat lexer count/fill with
indexed lexer and separate/shared parser output with original
grammar/diagnostics and independent lowering. 166867 cases,
32955 successful parses, 59909 copied subtrees, 362773 negative
checks. Native GCC SIMH/AAP PASS. Extra long early redirects,
repeated redirects, substitutions and seven-arm CASE included.
Overlap, scratch and output guards pass. Aggregate eliminated
payload/index 398728 words across separate successful cases is
not simultaneous RAM. Owner mock covers six success paths,
allocation refusal and both destructive/separate syntax cleanup.

| Completed candidate guest suite | Probes |
|---|---:|
| Minimal, KCC kernel | 120/120 |
| Minimal, GCC kernel | 120/120 |
| Standard-111, GCC kernel | 139/139 |
| Storage/redirection repeat | 16/16 |
| Substitution | 17/17 |
| Worker framing/budget | 20/20 |
| Observed wide | 10/10 |
| Observed nested | 25/25 |
| Total completed suites | 467/467 |

All eight completed candidate disks CLEAN. Fresh V62 controls:
storage 16/16 and wide 10/10, CLEAN. Separate initial V63 storage
attempt passed 12 probes then HALTed at V42 kernel PC004366 while
the terminal was entering WAIT after background CASE launch.
Matched V62 and V63 repeats both pass all 16. The exact fail-stop
site is the known root-specific critical-device loss, also seen
earlier on V54/V59 background SOURCE, but the immediate I/O cause
is not diagnosed. The failed run is retained; not counted as a
successful suite. This cannot exclude timing sensitivity to V63.

No new native KCC shell build, actual-terminal FG suite, full
32K/48K pressure, DTFS/TSFS integration or root fail-stop repair.
Complete worker stdin/line-limit/contextual equivalence remains
open. V63 is a private candidate, not an accepted production
replacement. No production source, compiler/kernel changes,
installation or commits.

## Evidence

    HOME/tmp/dsh-flat-arena-v63.BwIhRr
    HOME/tmp/dsh-flat-arena-tests-v63.UdJT6N
    HOME/tmp/dsh-flat-arena-owner-v63.ngYAG6
    HOME/tmp/dsh-flat-arena-link-v63.V2TMza
    HOME/tmp/dsh-flat-arena-standard-v63.GahT0A

Testkit tests/experiments/daimos-dsh-flat-arena-20261207-v63.h,
daimos-dsh-flat-arena-20261207-v63.py,
daimos-dsh-flat-arena-test-20261207-v63.c,
daimos-dsh-flat-arena-20261207-v63.sh,
daimos-dsh-flat-arena-integrate-20261207-v63.py,
daimos-dsh-flat-arena-link-20261207-v63.sh,
daimos-dsh-flat-arena-standard-20261207-v63.sh,
daimos-dsh-flat-arena-owner-20261207-v63.c,
daimos-dsh-flat-arena-owner-20261207-v63.sh.

    minimal DXR b441014d19b67a90be62086da4a4d7d28f3741a664cd3e89447a73084e09ca92
    DSHOVL02    525b967a32cd4dfda853ed3fd0096151fb8d0b677d7954f8be90cbb953b78d47
    standard    f9c1df673741182d5c3e6ad2fdbf142c6309409627ac0a62a2d2553e63ec42c0

    edcore-dsh-live-v4-kcc-off.hfIZWD
    edcore-dsh-live-v4-gcc-off.03Bfr9
    edcore-dsh-live-v4-gcc-on.oxIpwx
    edcore-dsh-live-v4-gcc-off.zMB83S
    edcore-dsh-live-v4-gcc-off.YTZDOd
    edcore-dsh-live-v4-gcc-off.R4e2DY
    edcore-dsh-live-v4-gcc-off.z96WWd
    edcore-dsh-live-v4-gcc-off.FFBMId

    edcore-dsh-live-v4-gcc-off.CEsJAm (V62 storage control)
    edcore-dsh-live-v4-gcc-off.8Nur2P (V62 wide control)
    edcore-dsh-live-v4-gcc-off.GT0NDf (V63 initial root HALT)

Active work: DAIMOS TODO_USERSPACE.MD, kernel fail-stop kcore-todo.md.
