# DSH builtin dispatch consolidation (V64)

Private experiment based on V63. V54 remains the accepted production
baseline. No language policy, postfix representation, worker protocol
or kernel ABI change.

## Implementation and native sizing

Right-justify significant SIXBIT digits for names of length 1..6.
Reject a leading space so a longer name cannot alias a shorter one.
UNALIAS uses its exact length and two significant words. Ignore
unused padding, never compare a name solely by its first word.
The enum still defines the authoritative builtin order. Function
lookup continues before builtin lookup, as in the actual V63 code;
the separate frozen-contract discrepancy is not fixed here.

Merge EXIT/RETURN status parsing, SET/EXPORT assignment splitting,
and WAIT/FG/BG job selection/status handling. Preserve arity,
status, default job choice, job state filters and foreground
handling. Keep the existing SOURCE counted argument path. All
other builtins decode only operands 1 and 2, not the command name
which the caller already validated. Merge that decode and dispatch
into a single local frame.

Matched GCC v260/DAS executor object comparisons, decimal words:

| Variant | TEXT |
|---|---:|
| V63 control | 5629 |
| Exact SIXBIT keys | 5622 |
| Switch | 5622 |
| Decode only operands | 5618 |
| Shared EXIT/RETURN | 5620 |
| Shared SET/EXPORT | 5624 |
| Combined with switch | 5586 |
| Combined without switch | 5594 |
| Shared job dispatch | 5565 |
| Merged decode/dispatch (selected) | 5560 |

All DATA7/BSS15. The initial combined generator had invalid case
labels; correcting its source transformation fixed compilation.
No compiler or assembler defect. Only the final merged variant
is linked and guest-tested. Native local frames: 43+32 ->60 words
(not a whole-call-stack bound). The selected variant saves 69
object TEXT words; resident fold plan saves 24->18 words.

| Linked measure | V63 | V64 |
|---|---:|---:|
| Minimal initial | 11769 | 11706 |
| Standard-111 initial | 13372 | 13307 |
| Parser window | 2004 | 2004 |

Minimal DXR image 020365, BSS004265, origin+stack02020 octal.
Standard image027373, BSS000360. Both overlay manifests verify;
fresh V54 controls byte-identical to retained images. Initial
net -63 vs V63, -319 vs V54, deficit1466 to10240. Rounded
initial 12288 unchanged.

## Qualification

Exact name classifier compared to original character-wise oracle:
77009 host and native SIMH cases, including all lengths 0..64,
all single SIXBIT digit changes of all builtin names, mutations
of unused digits/words, and all two-digit names. Full AAP run
reached the wall-time limit; no mismatch was reported. Explicit
curated 8013-case AAP matrix subsequently passes (all lengths,
sample significant/padding digits, all two-digit names).
Retain both timeout and passing evidence.

| Completed candidate suite | Probes |
|---|---:|
| Minimal KCC kernel | 120/120 |
| Minimal GCC kernel | 120/120 |
| Standard-111 | 139/139 |
| FG raw/cooked | 18/18 |
| Storage/redirection repeat | 16/16 |
| Substitution | 17/17 |
| Worker framing/budget | 20/20 |
| Observed wide | 10/10 |
| Observed nested | 25/25 |
| Total | 485/485 |

Nine completed disks CLEAN. Additional actual-terminal test passes
all five functional checks (partial pipeline launch recovery,
shell Ctrl-C, foreground Ctrl-Z, foreground Ctrl-C, newest FG),
clean HALT and disk. No stall/drop reported in that check.
Fresh V63 wide control 10/10 CLEAN.

New builtin boundary suite: V63 and V64 each 36/37; identical
READ failure, all remaining status, assignment, shift, job
selection, export and function-shadow cases pass. Both disks
CLEAN by explicit offline check after orderly HALT. The manual
promises READ NAME reads one S6REC record, but current builtin
calls READCHAR; vfs_readchar handles pipe/device only and rejects
regular file vnodes. ECHO READOK > file; READ NAME < file does
not populate NAME. This is a pre-existing contract defect, not
a change introduced by V64. Keep the failing fixture; repair
and qualify READ separately including EOF, repeated records,
TTY, pipe, and no loss from read-ahead.

Initial V64 storage attempt and fresh V63 storage control each
pass12 then HALT at exact V42 root-specific critical-device loss
PC004366 on WAIT after BG CASE. V64 repeat passes16/16. Same
site as V63/V54/V59 prior evidence; underlying I/O failure
undiagnosed. No claim of repair or proof of timing independence.

## Runtime

| Parent measure | V63 | V64 |
|---|---:|---:|
| Wide BRK | 13018 | 13018 |
| Wide VM | 13312 | 13312 |
| Wide SP | 11598 | 11598 |
| Nested BRK | 12840 | 12840 |
| Nested VM | 13312 | 13312 |
| Nested SP | 12106 | 12106 |
| Nested reserve | 182 | 182 |

Fresh matched V63/V64 wide; retained V63 nested. Wide workers
114475->110603 user instructions (-3872, 3.38 percent).
No elapsed-time claim. Exact v34 no-reload PASS all three
observed sessions: parent2869 words/29 READ, workers2435/23;
no additional startup or execution reads. Standard PS14336
vs V63 PS15360, momentary measurement, not peak qualification.

No full pressure, native KCC shell, DTFS/TSFS or worker full
compatibility qualification. V54 accepted; V64 experimental.
No production source/kernel/compiler changes, install or commit.

## Evidence

    HOME/tmp/dsh-builtin-v64.R9G3nS
    HOME/tmp/dsh-builtin-link-v64.lfLYaf
    HOME/tmp/dsh-builtin-standard-v64.Z7EXuR
    HOME/tmp/dsh-builtin-lookup-v64.O1ITys (full AAP timeout)
    HOME/tmp/dsh-builtin-lookup-v64.3FKKTz (full SIMH, curated AAP)

Testkit tests/experiments/daimos-dsh-builtin-size-20261207-v64.py,
daimos-dsh-builtin-jobs-20261207-v64.py,
daimos-dsh-builtin-lookup-test-20261207-v64.c,
daimos-dsh-builtin-lookup-20261207-v64.sh,
daimos-dsh-builtin-link-20261207-v64.sh,
daimos-dsh-builtin-standard-20261207-v64.sh,
probes/daimos-dsh-builtin-20261207-v64.txt.

    minimal DXR 87405b0d13dffb36963a8960c2924bb997ae41e0578b0217138a35fbe016b6f5
    DSHOVL02    caae40ea3a50cf5620f452ab5bc8610776674a58fe80d42b9173d2c76715a110
    standard    a89cacaf6036d5bf21f19bebe93581162b50a1c4a309fd4b0149501f32c25ee5

    edcore-dsh-live-v4-kcc-off.K41kJt
    edcore-dsh-live-v4-gcc-off.zmaQKV
    edcore-dsh-live-v4-gcc-on.rrhOJw
    edcore-dsh-live-v4-gcc-off.gmEKR5
    edcore-dsh-live-v4-gcc-off.FQXQIU
    edcore-dsh-live-v4-gcc-off.Ud7OXP
    edcore-dsh-live-v4-gcc-off.HlJv40
    edcore-dsh-live-v4-gcc-off.JcFE3o
    edcore-dsh-live-v4-gcc-off.dWmBJN
    edcore-dsh-live-v4-gcc-off.3IbMhe (V63 wide)
    edcore-dsh-live-v4-gcc-off.QOcdPe (V63 READ failure)
    edcore-dsh-live-v4-gcc-off.pjBeK8 (V64 READ failure)
    edcore-dsh-live-v4-gcc-off.U28jW1 (V64 root HALT)
    edcore-dsh-live-v4-gcc-off.tHnhtK (V63 root HALT)

Actual-terminal evidence under terminal-v64 in experiment root.
Active tasks in DAIMOS TODO_USERSPACE.MD and kcore-todo.md.
