# DSH packed path, wildcard and alias processing (V69)

Completed private C-only optimization based on V66. V54 remains
the accepted production shell. User direction: do not sacrifice
hot-path performance for size; slower cold paths may be considered.
Apply historical lessons from TENEX packed string processing and
JOSS early classification without altering language semantics.

## Implementation

Use the existing native dsh_s6_append_s6 primitive from C for
the command suffix in PATH search and the name suffix in glob
path joins. Preserve the different separator rules: PATH accepts
any existing trailing slash, glob joins suppress a slash only
for the root or empty prefix. The native append preserves the
old fitting-prefix behavior on overflow. No new native routine.

Inspect plain counted argv records for wildcards before making a
temporary dsh_s6 object. Materialize the pattern only if it has
an unquoted wildcard. Classify glob components while copying
their characters and quote bits instead of scanning the new
component again. This applies the JOSS principle of doing
classification during existing work.

Alias expansion builds replacement words in one traversal using
the shared argv insertion and arena storage operations. Move quote
masks with their logical arguments; discard the entire expanded
argv on failure as before. No new persistent tables. The old
algorithm scans to count replacement words, then scans again
to copy each range. The new algorithm can move indices and masks
multiple times; this is a measured tradeoff, not a proof of
improvement for every possible alias length. Keep dynamic function,
builtin, alias and expansion lookup policies unchanged. In
particular do not preclassify commands before expansion and alias
resolution, since the eventual command can change.

## Native sizing

Matched private GCC v260 and DAS; no compiler/assembler change.

| C variant | Executor TEXT |
|---|---:|
| V66 control | 5430 |
| Packed suffix append | 5387 |
| Direct wildcard scan and early component classification | 5433 |
| Both | 5390 |
| Single-pass alias only | 5399 |
| All three changes | 5359 |

All DATA7/BSS15. The three-word increase of the wildcard-only
variant is intentionally retained in the combined experiment
for its avoided scan/materialization; qualify combined behavior
and runtime rather than claim independently measured speedups.
Other variants are object-only, not accepted implementations.

| Linked measure | V66 | V69 |
|---|---:|---:|
| Minimal initial | 11635 | 11564 |
| Standard-111 initial | 13236 | 13165 |
| Parser window | 2004 | 2004 |

Minimal DXR image020147 BSS004265, standard image027155
BSS000360; load origin and stack02020 octal. Both fresh V54
controls byte-identical to retained images. Both minimal
manifests verify. Net -71 words in both profiles, -461 vs
accepted V54 initial12025. Target deficit1324 to10240.
Rounded initial VM12288 unchanged. Generic libc u_s6_join
unchanged.

## Qualification

Host differential uses the actual generated V66 and V69
functions with the existing portable SIXBIT helpers. 25092
path/wildcard comparisons: all 65x65 length pairs, slash and
non-slash prefix tails, two join functions, and all 64 SIXBIT
digits at all 64 positions, quoted/unquoted. 1200 alias cases
cover original argc1..24, replacement counts0..24, single
and repeated spaces, quoted original masks, overflow and
forced relocation on every grow. Compare exact outputs,
status and quote masks, verify owner cleanup. This is a
logical allocation mock, not native heap pressure evidence.
The native append primitive has prior separate V52 coverage.

| Completed candidate guest suite | Probes |
|---|---:|
| Minimal KCC kernel | 120/120 |
| Minimal GCC kernel | 120/120 |
| Standard-111 GCC kernel | 139/139 |
| Focused PATH/alias/glob repeat | 16/16 |
| Observed wide RUN | 10/10 |
| Observed nested SOURCE | 25/25 |
| Total | 430/430 |

All six completed candidate disks CLEAN. Fresh V66 controls
for focused repeat, wide, nested total51/51, CLEAN.
Initial focused control and candidate both 14/16: changing
PATH in the parent and restoring it with SET left child PATH
unexported, so two DSH -C glob tests could not find ECHO.
Move PATH search into its own child process. The corrected
matched suite passes all 16; the initial failed logs remain.
No new defect attributed to V69 from this fixture mistake.

## Runtime

Fresh matched V66/V69 SIMH observer using exact map and bundle.

| Parent peak | V66 | V69 |
|---|---:|---:|
| Wide BRK | 13018 | 13018 |
| Wide SP | 11592 | 11592 |
| Nested BRK | 12840 | 12840 |
| Nested SP | 12100 | 12100 |
| Nested stack reserve | 188 | 188 |
| Focused PATH/alias/glob BRK | 12807 | 12857 |
| Focused SP | 11758 | 11756 |
| VM in all three suites | 13312 | 13312 |

The focused BRK increase of 50 words is retained as a caveat;
allocation/timing cause not isolated. No new page saving or
full-pressure bound. Standard PS14336, momentary not peak.

| Worker suite | V66 user instructions | V69 user instructions |
|---|---:|---:|
| Wide (2 workers) | 107478 | 106993 |
| Focused (5 workers) | 281621 | 275353 |
| Nested (3 workers) | 140744 | 139446 |

Each of the ten matched workers improves. Focused per-worker
counts 67981->67302 (many arguments/alias),
50835->49711 (spaces/empty argument), 52034->51492 (PATH),
50582->49169 (mixed quoted glob), 60189->57679 (alias/glob).
Instruction counts are not actual PDP-6 elapsed times.
Exact v34 startup-only I/O passes all six matched sessions:
parent2869 words/29 READ, workers2435/23, no reload.

No new native KCC shell, actual-terminal FG, separate malformed
worker, complete pressure or DTFS/TSFS tests. Existing READ
regular-file defect, root fail-stop and worker compatibility
gates remain. V69 private candidate, V54 accepted. No
production DSH/libc/kernel/compiler changes, install or commit.

## Evidence

    HOME/tmp/dsh-packed-path-v69.WAqgwW
    HOME/tmp/dsh-packed-path-test-v69.mYGi1B
    HOME/tmp/dsh-packed-path-link-v69.EYw68M
    HOME/tmp/dsh-packed-path-standard-v69.EmPfVU

Testkit tests/experiments/daimos-dsh-packed-path-20261207-v69.py,
daimos-dsh-packed-path-test-20261207-v69.c and .sh,
daimos-dsh-packed-path-link-20261207-v69.sh,
daimos-dsh-packed-path-standard-20261207-v69.sh,
probes/daimos-dsh-packed-path-20261207-v69.txt.

    minimal DXR 530594a964265a4677bb7afc0c7c110da16ff90ed35552b8f6812d80a0996507
    DSHOVL02    d8593617ccf9b08f2819d259c58cd221bd037ab8b53d8f30999991205c09e36d
    standard    716572c5d1be23908e7150283c6abeaec01f7c781a50ab52d04ae1986dbc9797

    edcore-dsh-live-v4-kcc-off.1LC6Cp
    edcore-dsh-live-v4-gcc-off.KIybxL
    edcore-dsh-live-v4-gcc-on.sNIuFI
    edcore-dsh-live-v4-gcc-off.u1e8aO (wide)
    edcore-dsh-live-v4-gcc-off.1Tbquf (focused repeat)
    edcore-dsh-live-v4-gcc-off.LO6clb (nested)
    edcore-dsh-live-v4-gcc-off.JLdKus (V66 wide)
    edcore-dsh-live-v4-gcc-off.NYqaAo (V66 focused repeat)
    edcore-dsh-live-v4-gcc-off.KJxxgk (V66 nested)
    edcore-dsh-live-v4-gcc-off.e1wtPM (V66 initial fixture error)
    edcore-dsh-live-v4-gcc-off.P2O37A (V69 initial fixture error)

Active work in DAIMOS TODO_USERSPACE.MD.
