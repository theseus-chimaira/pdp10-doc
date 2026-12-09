# DSH shared job-control TTY paths and bounded pipeline scratch (V50)

Source-matched incremental acceptance on 2026-12-07. Current DSH
status: DSH.MD. All pending work is in DAIMOS TODO_USERSPACE.MD.

## Implementation and defect

Single external commands, pipelines and FG share the TTY give, take
and mode-query helpers. Give sets the selected terminal mode before
transferring foreground ownership; take restores the shell's foreground
group before restoring its RAW editor mode. Existing interactive and
attached-terminal conditions remain at the respective call sites.
Noninteractive group workers do not seize the original shell's TTY.

The V49 partial pipeline launch failure and refused FG CONT branches
reclaimed foreground ownership without restoring RAW mode. V50 uses
the common take helper in both branches. A V49 control with actual
DCS bytes reproduces the partial pipeline defect: CAT ! NOSUCHCOMMAND,
then partial ECHO input and Ctrl-C, returns to LOGIN instead of the
shell prompt. The harness times out waiting for the prompt and
terminates the private control guest; its private disk is DIRTY.
No original fixture is modified. V50 passes the same input sequence
on all three profiles and completes an orderly HALT. Refused CONT
is independently injected by the host syscall fixture; the trace
must be COOKED, SETFG child, failed CONT, SETFG shell, RAW.

Decimal parsing accepts a start position rather than copying the
numeric suffix of a percent-prefixed job reference. Decimal bounds
and error returns are unchanged. Explicit slot and process-group
lookup and default recency use one shared eligibility scan. Stable
slots and state/recency filtering remain unchanged.

A binary pipeline of N stages requires at least 2*N-1 AST nodes.
With the existing 16-node bound, at most eight stages are possible.
The stage vector therefore needs eight words rather than 24.
The collector rejects a ninth stage before storing it. The launch
PID output is initialized to -1 and explicitly checked after success;
a missing PID cannot enter group ownership or wait bookkeeping.
This resolves the earlier possible-uninitialized host warning by
enforcing the caller's success contract, not suppressing a warning.

## Matched build and measurements

Private GCC v260, same compiler and profiles as V49.

| Build/component | V49 | V50 |
|---|---:|---:|
| Executor TEXT | 6253 | 6199 |
| Executor DATA | 4 | 4 |
| Executor BSS | 15 | 15 |
| Chained minimal image (octal) | 021730 | 021637 |
| Chained minimal BSS (octal) | 004235 | 004235 |
| Initial chained minimal words | 12421 | 12364 |
| Initial standard-111 words | 14015 | 13958 |
| Local pipeline frame | 56 | 40 |

The first shared-TTY/numeric-parser trial used 12375 initial words.
The selected complete trial saves 57 linked words, including 54
executor TEXT words. The 1980-word static and 426-word optional
overlay windows are unchanged. No new heap allocation or stack
reserve change. The local frame saving is not a measured reduction
in the maximum across the complete shell call chain.

## Acceptance

Source-linked host cleanup fixture checks stable-slot BG recency,
explicit slot/group/default filtering, malformed references, numeric
bounds, failed CONT TTY restore, eight-stage collector and ninth-stage
guard. Existing RUN 4225 length pairs per profile, exact worker blocks,
argv expansion, compact AST/function ownership and FD/group rollback
tests pass. No new compiler defect found.

| Guest suite | Probes |
|---|---:|
| V42 KCC kernel, chained minimal | 120/120 |
| V42 GCC kernel, chained minimal | 120/120 |
| V44 system, standard-111 | 139/139 |
| Observed wide RUN | 10/10 |
| Observed nested SOURCE/functions | 25/25 |
| Actual terminal, KCC/GCC minimal and standard | 6/6 each |
| Native FG helper, KCC minimal | 18/18 |
| Native FG helper, GCC minimal | 18/18 |
| Native FG helper, standard-111 | 25/25 |
| Total | 493/493 |

Separate matched V49 wide control 10/10. All 12 successful guest
sessions (11 candidate, one control) orderly HALT, D6FS CLEAN and
zero DCS stalls/drops. The failing V49 terminal control is excluded.
Full minimal TX bytes 27397 each, standard 28212, wide 985 each,
nested 1772, focused FG 803 each minimal and 1152 standard.
The native FG helper checks repeated stop/continue with saved
RAW and COOKED modes, including a pipeline. The actual DCS tests
exercise partial pipeline failure, raw input cancellation, foreground
Ctrl-Z, FG/Ctrl-C and most-recent default FG with an older retained job.
The refused CONT test is host injection, not a native failure event.
All candidate shells use GCC; reused matched V42/V44 system fixtures.

| Observed parent metric | V49 | V50 |
|---|---:|---:|
| Wide BRK peak | 14088 | 14088 |
| Wide VM peak | 14336 | 14336 |
| Wide SP max | 12624 | 12624 |
| Nested BRK peak | 14040 | 14040 |
| Nested VM peak | 14336 | 14336 |
| Nested SP max | 13112 | 13112 |

Nested V49 comparison uses the retained V49 measurement. Remaining
stack reserve 200 words. The v34 exact no-reload oracle passes
all three observed runs: parent 2828 words / 29 READ, workers
2394 words / 23 READ, startup only. Wide matched worker instruction
counts 131454 -> 131450, not evidence for a meaningful timing gain.
No runtime VM page reduction.

Evidence HOME/tmp/dsh-job-paths-v50.HJZgTh: shared, compact,
standard, observer-v50, host/guest/terminal logs and private terminal
copies. Guest directories under HOME/tmp:

    edcore-dsh-live-v4-kcc-off.jSm6DS
    edcore-dsh-live-v4-gcc-off.9D72m3
    edcore-dsh-live-v4-gcc-on.DLVr76
    edcore-dsh-live-v4-gcc-off.TwtdVG (V49 wide control)
    edcore-dsh-live-v4-gcc-off.1yhsts
    edcore-dsh-live-v4-gcc-off.hH3KhH
    edcore-dsh-live-v4-kcc-off.nhntja (FG)
    edcore-dsh-live-v4-gcc-off.PWQhHy (FG)
    edcore-dsh-live-v4-gcc-on.74PnqI (FG)

    minimal DXR a324c83c84d868c5c6853b486aaff0323dcb711820f438b13167816faa3ee44a
    DSHOVL02    dd4d4b25715f7c898492c22920c4adadde7a4a7aec6fa3b1cc01fee9aafc0262
    standard    d3014bcc9a6404be74ee54b73841161313a98594d26a3c779afbfdafd1882892

No installation, commit, kernel change or fresh KCC-shell build.
Full memory-pressure, DTFS/TSFS and remaining job-control gates
were not exercised by these fixtures.
