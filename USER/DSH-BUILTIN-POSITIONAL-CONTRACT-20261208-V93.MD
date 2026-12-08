# DSH builtin resolution and positional identity (V93)

## Contract decision

Retain the already frozen DSH_DESIGN.MD contract, rather than changing
it to match the divergent implementation. Alias preprocessing remains
before resolution; builtins precede shell functions, which precede an
explicit path or PATH search. Definitions colliding with builtin names
remain syntactically legal but cannot shadow the builtin. No new syntax
or namespace restrictions. Functions still shadow external commands.
Function and builtin pipeline restrictions and redirection policy remain
unchanged. $0 retains the invocation's shell or script identity,
including during nested functions and SOURCE. Other positional operands
belong to the current frame; SHIFT and RETURN restore the caller's view.
Ordinary global variable assignments retain their existing semantics.
This deliberately changes the old function-before-builtin and function
name as $0 behavior, so scripts depending on that discrepancy must change.

## Implementation and size

Apply to regular DAIMOS userland/dsh/dsh_exec.c and private V90-derived
executor. Classify builtin once before function lookup; retain assignment
and external launch paths. Remove the function name argument and $0
save, overwrite and restore. No new hand-written assembler, allocation,
ABI, limits, resident data or parser changes. Exact V90 object reproduced
before replacement. V90 and V93 function prologue local allocation5->4
words, not a whole-shell peak measurement.

| Private minimal | V90 | V93 |
|---|---:|---:|
| Executor TEXT | 5030 | 5026 |
| Executor DATA/BSS | 7/7 | 7/7 |
| Image octal | 017103 | 017077 |
| BSS octal | 003453 | 003453 |
| Parser window | 1618 | 1618 |
| Initial VM | 10622 | 10618 |

Net -4, remaining378 to10240. Normal/STRIP manifest pairs valid,
archive order differs, no additional object stripped. Actual regular
GCC initial12049->12046; KCC15406->15393. Function calls now perform
builtin classification before function search; builtins skip function
search. No matched execution timing or peak-memory claim. Existing
function redirection limitations are outside this repair.

## Qualification

Versioned guest probes cover SET collision, alias to builtin, TRUE
function shadowing external TRUE, explicit external TRUE path, DSH -C
identity, script identity, nested G/F frame with SHIFT, SOURCE with
explicit positional arguments inside F, RETURN7 with outer frame
restored. All output and status assertions use actual executed lines.
Exact V90 negative control 14/18; four expected contract failures
(builtin collision, -C identity, nested script identity, SOURCE
identity), orderly HALT and manually verified CLEAN. V93 18/18 each
on V91 GCC/KCC kernel; regular GCC and KCC monolithic minimal 18/18
each. Extended suites (13 new,115 old,16 READ,5 harness)149/149 each
on V93 normal/GCC and STRIP/KCC. All six candidate guest runs CLEAN.
PS12288 private,13312 regular GCC,17408 regular KCC, not peak bounds.
Exact layered replay verifies all four original hashes without old
scratch directories, matched tools required.

Normal DXR 9912cf9d8eea4040ef26afc6032d409eaffcd4589f58d20d30cb02116e3218ea
Normal bundle 0b600fa8f15a213f6c2c6732d5a041c944401e509bd73d10813b892cf356d8fe
STRIP DXR bba637449a41e2e988bc616072359c0d8bdd5f60499eaba77409a2de05e18340
STRIP bundle d376cdb8a0c0600c67816904a56cbe44707a90955e84f3a751b1fbbaf44c1295

Testkit probes/daimos-dsh-lookup-positional-20261208-v93.txt,
experiments/daimos-dsh-executor-20261208-v93.c, lookup-link script,
dsh-v93-replay-20261208. Evidence HOME/tmp/dsh-lookup-v93.R8J7zd,
dsh-lookup-link-v93.puvr1egv,dlink-strip-dsh-v76.1dfuip2w,
dsh-v93-replay.r9z6n6d9,dlink-strip-dsh-v76.3qgo07mb,
edcore-dsh-live-v4-gcc-off.ZSPRVb,kcc-off.RHXr0y (focused),
gcc-off.zfRHs3,kcc-off.NWBKUp (regular),gcc-off.EQA22K (negative),
gcc-off.7jqUBE,kcc-off.eT9fkB (extended). V54 remains the historical
accepted compact checkpoint; the corrected V93 contract is in regular
source too. Production compact IR integration, full standard/tape,
pressure and native KCC compact shell remain open. No install or commit.
