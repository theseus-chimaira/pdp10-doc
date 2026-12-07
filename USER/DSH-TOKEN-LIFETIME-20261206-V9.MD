# DSH: token arena lifetime and stack-overflow repair (v9)

The positional frame optimization is implemented in
DSH-POSITIONAL-VIEWS-20261206-V10.MD; the measurements below
describe v9.

## Defect and correction

The v8 function regression was not another aggregate-copy failure.
A private, read-only SIMH instruction-boundary observer identifies the
overlay shell by its resident manifest, and checks AC17 against the
initial VM end. BRK can grow the VM without growing the stack reserve.
In the 96K fixture the initial extent is 15360 words and the reserved
stack starts at 14336. The old shell crossed its fixed stack boundary
at 15363 and subsequently reached 15404, 44 words beyond the end.
It then failed external command lookup, including after the combined
stored-function call F AGAIN; G. The old main frame is 568 words;
the token array alone is 32 * 17 = 544 words.

The parser owns its tokens only until it has copied arguments and
other live values into the AST. Keeping a full token array in the
outer C frame during execution was a lifetime error. The script now
holds a pointer, token count and depth. Its token arena is allocated
from the shared DSH heap on demand, retained across incomplete source
lines, and freed immediately after parsing, before evaluating the
AST. Reset/cancel, syntax-error cleanup, end of script and the -C/-S
path also release it. Fresh script descriptors use DSH_SCRIPT_INIT.
Empty input and incomplete statements preserve the current status
instead of publishing an uninitialized local status. Blank lines in
pending statements retain the continuation prompt.

The new main frame is 25 words, saving 543 stack words. No stack
reserve increase, grammar change, resource-limit decrease, kernel
change or compiler workaround. The parse allocation still has the
full 32-token capacity (544 words plus heap metadata); freed interior
space can be reused by the allocator, but only free tails can reduce
BRK. This is a lifetime/safety correction, not a claim that 544 words
have disappeared from the maximum VM demand.

## Matched GCC v236 evidence

| Minimal profile | Image octal | BSS octal | Initial logical words |
|---|---:|---:|---:|
| v8 monolithic | 027667 | 002111 | 14352 |
| v9 monolithic | 027753 | 002111 | 14404 |
| v8 overlay | 023444 | 006722 | 14598 |
| v9 overlay | 023530 | 006722 | 14650 |

Both variants grow by 52 code words. Rounded initial allocation
remains 15360 in the overlay case. Both builds retain the original
1024-word stack reserve. Overlay pair uses the same 2440-word
window and 2792-word DSHOVL02 file size as v8; manifest identity is
updated and verified by the shared packer.

The corrected overlay shell passes the 12-probe function suite twice
on the existing 96K KCC kernel fixture with GCC-v236 DSH and accepted
DAS V14 artifacts. This includes both stored functions, redefining
F, the combined call, subsequent FOR, TRUE, PS and orderly HALT.
Both postflight D6FS checks report CLEAN. The second run uses the
read-only stack observer. No stack boundary violation occurs. The
last logged high-water crossing is SP 14859 (next 32-word reporting
boundary 14880), at least 480 words below the fixed end 15360.
The trace samples current VM at 17408 during that run; PS reports
16384 in both runs. These are not a full VM high-water measurement.
The 12K and 16K runtime limits are not demonstrated.

Host minimal input/startup 12 cases, direct lexer/parser and fixed
resource contract PASS. The separate minimal live suite still passes
the first seven cases including -C and command substitution, then
fails at the existing pipeline root-I/O HALT 004545. The remaining
pipeline cause is not classified. This is not a full conformance
or TSFS/DTFS acceptance. The independent compiler aggregate
regression was already established PASS for the same v236 compiler;
no new compiler fault or compiler installation in this stage.

The testkit observer is
tests/validation/daimos-dsh-stack-observer-20261206-v9.py, adapted
from the existing DAS observer. It compares with the initial extent,
not the current dynamically resized VM. The existing function probe
runner provides a repeatable positive and negative regression.
Retained evidence under HOME/tmp:

    dsh-stack-v9.GXLr14
    dsh-token-v9.OjkNBI
    edcore-dsh-live-v4-kcc-off.nkk4p7   old observed failure
    edcore-dsh-live-v4-kcc-off.Ukq9Hk  corrected functional run
    edcore-dsh-live-v4-kcc-off.1BT9tB  corrected observed run
    edcore-dsh-live-v4-kcc-off.LjtrXZ  remaining pipeline failure

Next work: diagnose the independent root transfer failure; compact
token and AST payloads and positional argument frames without
reducing limits. In particular a pointer-based positional frame
would avoid the existing fixed 24-record array and destructive
save/restore swaps; preserve documented SOURCE and SHIFT semantics.
Measure worst-case nested scripts/functions and physical tape I/O.
No commit, production install or normal boot packaging change.
