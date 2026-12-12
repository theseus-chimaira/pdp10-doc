# DSH: separate interactive/session code and two-phase startup (v29/v30)

This dated report records its own revision and test scope, not the current
DSH status. Current state: DSH.MD. Open implementation work: DAIMOS TODO_USERSPACE.MD.

## Source study and measurement

The P2 task investigates separate script and interactive lifetimes,
while retaining one language engine and avoiding repeated tape reads.
A private script-only measurement build from the v28 sources removes
the interactive input/prompt/login/history/editor code, rejects a login
or interactive loop, and retains the script/command/capture paths.
It is not a distributable feature profile or a runtime acceptance test.
The standard measurement still links the completion helper in the
executor object; its size is a conservative result for this exclusion.

| Monolithic initial words | Full v28 | Script-only measurement | Delta |
|---|---:|---:|---:|
| Minimal | 12675 | 12286 | -389 |
| Standard all features | 14071 | 12435 | -1636 |

GCC v248, -Os, PDP-6, existing stack allowance. The minimal script-only
measurement is two words below 12K before dynamic demand; neither
measurement includes a new conditional overlay dispatcher. No new
rounded peak or runtime reduction demonstrated.

## Implemented preparatory changes

V29 moves input, prompt, history/editor/completion integration and
login/session code to dsh_interactive.c with a narrow header. Shared
input storage remains resident; the same main, lexer, parser, executor,
READ, SOURCE, functions and job control remain. Both existing builds
still link the module resident. Host test fixtures use the extracted
module and maintain the prior behavioral/resource checks. The module
boundary is not itself a memory saving.

V30 separates allocation-free dsh_start_classify from dsh_start_apply.
Classification checks command/capture/script arguments and decides
whether a loop is interactive or a login before importing the environment.
Only apply initializes state and imports variables. In the existing
one-shot INIT image the two calls use the same verified active image;
loader active-ID check returns before seeking/reading. The resident
continuation can reserve a future optional window between these calls.
Monolithic builds call the same two functions through start_prepare.
RAW terminal entry moved after successful mandatory overlay loading
and close; failures before that point do not enter RAW. Existing -L
with non-TTY input still runs login profiles; -C/-S/file never enter
interactive mode merely because stdin is a TTY. Host fixture explicitly
checks classify does not import environment/change state/enter RAW,
apply runs once, invalid args do not import, and RAW refusal propagates.

| Profile | V28 | V29 | V30 |
|---|---:|---:|---:|
| Minimal monolithic | 12675 | 12684 | 12737 |
| Minimal overlay | 12892 | 12901 | 12928 |
| Standard all features | 14071 | 14082 | 14135 |

Matched GCC v248. V30 overlay parser 2016, window 2020 unchanged;
INIT 405 (was 380), bundle 2433. Initial rounded extent 13312.
Both v29/v30 each pass 33/33 DCS expansion/nested SOURCE/interactive
probes on prebuilt 96K diagnostic kernel and DAS V14. PS sample 14336,
D6FS CLEAN. Host startup 17 cases, history, editor, literal and resource
contract PASS for v30; both standard links PASS. No fresh instrumented
peak or physical RAM/tape measurement. No new compiler/assembler
fault. No new KCC compilation, production install or commit.

The V30 boundary was subsequently extended by V31/V32 to a verified
optional pinned interactive window. The completed implementation is
documented in DSH-DYNAMIC-INTERACTIVE-20261207-V31.MD and
DSH-CHAINED-OVERLAYS-20261207-V32.MD.

Evidence under HOME/tmp:

    dsh-interactive-split-v29.NanGmV (script-only measurements)
    dsh-interactive-module-v29.XhcBhU (v29 both profiles)
    dsh-start-phases-v30.KfEQbk (v30 both profiles)
    edcore-dsh-live-v4-kcc-off.Fl6p9v (v29 33/33)
    edcore-dsh-live-v4-kcc-off.SIie15 (v30 33/33)
