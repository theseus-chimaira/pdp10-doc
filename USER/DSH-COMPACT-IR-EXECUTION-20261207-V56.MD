# DSH compact IR direct execution: V56 transitional experiment

V56 is an isolated feasibility build, not an accepted production
shell. V54 remains the accepted source-matched baseline. The user
selected 10 KW (10240 initial words including stack and load origin)
as the optimization goal for the chained minimal profile on
2026-12-07. Active tasks and acceptance gates are in DAIMOS TODO_USERSPACE.MD.

## Implementation and boundary

V56 lowers eligible parsed trees to the V55 compact body and frees
the old node and token allocations before executing the body.
The lowering is a transitional two-pass count/fill path. During
lowering both representations coexist. Unsupported trees (PIPE,
BG, DEF and the unused standalone SUBST node type) remain wholly
on the existing V54 evaluator. Calls to stored functions use
the existing storage and evaluator. No binary input or worker
transport is exposed. Lowered bodies originate only from the
trusted current parser; the V55 wire validator is not linked.

The compact evaluator implements EMPTY, SIMPLE, LIST, AND, OR,
IF, NOT, FOR, WHILE, UNTIL, CASE and GROUP. It preserves the
status-publishing boundary, return/exit checks and tail transitions.
FOR and CASE consume inline packed records and reuse the existing
expansion, variable and wildcard operations. SIMPLE constructs a
temporary old command view and invokes the real existing
dsh_exec_simple_node, including its expansion, builtin and RUN paths.
No independent substitute shell evaluator or mocked system call
is used in the guest tests. The adapter's fixed argument index
is a transitional stack cost, not a desired final design.

The testkit generator takes current V54 source and inserts the
experimental codec/evaluator and the bounded lowering branch.
The production DAIMOS sources remain untouched. Rebuilding the
V54 control before the experiment yields a byte-identical DXR.
Compile only the generated executor with the exact control
compiler command, substituting its private source path and
adding the original DSH header directory. Reassemble the
private object, regenerate the fold plan and relink/verify
both manifests using the ordinary build target.

## Measured native size

Matched private GCC v260, DAS and chained minimal build.

| Component | Words |
|---|---:|
| V54 control-flow span (loop through status boundary) | 319 |
| V56 direct control-flow span (FOR through status boundary) | 293 |
| V56 temporary SIMPLE adapter | 69 |
| V56 lowering span (trusted encoder only) | 318 |
| V56 supported-tree predicate | 21 |
| V56 net linked increase, including integration | 769 |

The spans are taken from actual DAS labels, not C line counts.
The trusted encoder does not include the separate wire validator
measured in V55. The 26-word smaller direct control-flow span
is not an integrated net saving. V56 duplicates the old execution
path to isolate and test the new one; it must not be accepted as
the final shell architecture.

| Component | V54 | V56 experiment |
|---|---:|---:|
| Executor TEXT | 6029 | 6798 |
| Executor DATA/BSS | 4/15 | 4/15 |
| Chained image (octal) | 021264 | 022665 |
| BSS (octal) | 004064 | 004064 |
| Initial words | 12025 | 12794 |
| Rounded initial VM | 12288 | 13312 |
| Pinned parser window | 1875 | 1875 |

Both primary and interactive overlay manifest verification passes.
The accepted V54 deficit to the 10 KW initial target remains 1785
words. No saving is credited for this transitional build.

## Guest acceptance of the experiment

Actual native GCC-built experimental shell, matched existing V42
KCC/GCC kernels and V40 private simulator. No fresh kernel, KCC
shell build, standard profile or separate real-terminal suite.
The existing unsupported-tree paths remain active, so the matrix
is not evidence of full compact IR semantics.

| Suite | Probes |
|---|---:|
| KCC kernel, chained minimal | 120/120 |
| GCC kernel, chained minimal | 120/120 |
| Focused substitution | 17/17 |
| Observed wide RUN | 10/10 |
| Observed nested SOURCE/functions | 25/25 |
| Total experimental candidate | 292/292 |
| Matched V54 wide control | 10/10 |

All six private guest disks CLEAN, orderly HALT. The V34 exact
no-reload checker passes all three observed sessions: parent
2723 startup words/28 READ; workers 2289 words/22 READ. No
additional overlay loads. No independent direct-path entry count
or complete context/authorization validator is claimed.

| Observed parent metric | V54 | V56 |
|---|---:|---:|
| Wide BRK peak | 13064 | 14260 |
| Wide dynamic demand above rounded initial floor | 776 | 948 |
| Wide VM peak | 13312 | 14336 |
| Wide SP max | 11595 | 12649 |
| Nested BRK peak | 13016 | 14004 |
| Nested VM peak | 13312 | 14336 |
| Nested SP max | 12088 | 13207 |
| Nested stack reserve | 200 | 105 |

V54 nested result retained from its accepted measurement, wide
comparison fresh. Normalizing for the 1024-word floor shift,
nested SP demand rises 95 words. Wide demand increases by 172
words. The two measured wide worker lifetimes execute
51647+61006 vs 52508+61837 user instructions (1692 more, about
1.50 percent). No runtime improvement is demonstrated. This
result establishes direct execution feasibility and identifies
the cost of transitional allocation and adapter paths.

## Evidence

    HOME/tmp/dsh-ir-execution-v56.XnzPx0
    tests/experiments/daimos-dsh-ir-execution-20261207-v56.inc
    tests/experiments/daimos-dsh-ir-build-20261207-v56.py

The evidence root includes the generated source, original build
log, rebuilt V54 pair-v31.TROuvf, V56 pair-v31.ur7pn1, label
inventory, both builds, observer-v56 and all guest logs.

    edcore-dsh-live-v4-kcc-off.u3ZHo9
    edcore-dsh-live-v4-gcc-off.Yi65Dn
    edcore-dsh-live-v4-gcc-off.vHDArY
    edcore-dsh-live-v4-gcc-off.BfetCq (V54 wide)
    edcore-dsh-live-v4-gcc-off.Byen7y
    edcore-dsh-live-v4-gcc-off.YVZCf9

    V54 control 53a33f93a0414d3b84db6e86f9c85c280ea8c935e449cf4dd5a28c4b981dd548
    V56 DXR     88d8707c8f60687a72aaa4f94c1de5e14ca4b43ccbcc16af4f0e43ea175f9ef2
    V56 bundle  f8cc16a11780c52dc54d2d068c05947097347d3c7ea549266e3419b2ade27f47

V54 remains accepted. No installation, commit, compiler or kernel
change. The prototype does not meet the optimization goal.
