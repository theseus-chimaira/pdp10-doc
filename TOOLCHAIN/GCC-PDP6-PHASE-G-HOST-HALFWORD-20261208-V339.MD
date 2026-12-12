# PDP-6 GCC Phase G host-tool and halfword evidence rebind v339

2026-12-08. Preserve previous classifications; rebind exact observations,
not a new instruction classification or a full processor regression.

## Host tools

DAS and DAS2 rebuild byte-identically from current DAS sources.
P10FOLD, OBJDUMP and P10SUPER rebuild byte-identically from DAIMOS
43d5d54e. Their direct-object sources are unchanged. The later shared
DOBJ changes concern archive read/write APIs unused by these three
tools. Current-source P10FOLD and OBJDUMP candidates also pass the
bounded regressions; no replacement required. Six host phase checks,
53 DOBJ1 and 58 DOBJ3 live checks, the corresponding candidate tests,
101 combined ABI commands and both local-section fold regressions pass.

The installed KCC exactly reproduces from e10e46f and fails the old
TLZ immediate negative control. Current 3f7bc1f contains c183018,
the correction to complement and extract only the target 18-bit LH.
No code workaround or new target rule. Old/new masks and caller DOBJ
bytes are identical (DAS previously truncated the oversized operand).
Install only the host KCC executable transactionally; backup retained,
no rollback. Both PDP-6 models pass 234 mask checks each, all 39 TLZ
immediate checks pass, the host personality test passes, and all 12
GCC/KCC memory integration model runs pass. All installed compiler
and archive identities except the host KCC executable are preserved.
KCC SHA256 05451a81eba0cb4ad11130a63604956be4339d436ef8a9034f27babf67ba03a4.

## Existing halfword proof and request evidence

All 30 historical v257 definition bodies and operand/RTL rows match
current v333 inventory. Retain 2814 independent bit truth checks.
Fresh GDB recognition, constraints, length and printer observations:
four profiles, 1096 cases, exact encoded probe objects. All 232
original no-library guest groups (224 semantic, eight requests)
relink with live DLINK v124 to identical complete image/map bytes.
Check historical model identity and result markers; retain 464
outcomes, 120 intentional negatives, 27072 positive checks in the
semantic domain. These are not new emulator runs.

Rebuild the AAP request observer from exact model inputs. Its binary
hash changes because the generated source path is embedded. Execute
eight fresh observer groups; all 688 marked intervals and all 4816
ordered request records plus HALT/result markers match the original.
Merged stdout/stderr order differs but neither record stream differs.
All eight injected extra-read controls reject. Initial preflight
caught concurrent DLINK change; initial observer binary equality
assumption was too strict. Both issues resolved, no target defect.

## Concurrent DLINK maintenance

The independent DAIMOS workstream installed v124 (MRES-only output)
and v126 (MRES extent checks) during this work. Both installations
retain the exact v338 2700-guest and dependency/console rebind report
hashes. The v126 source rebuild matches the live binary. Its recorded
matrix covers 378 DXR, 126 MRES-only, 126 paired and nine negative
cases. All 232 additional v339 halfword images/maps relink exactly
with v126, preserving the 464 outcomes and 688 observer intervals.
No source modification or replacement of DLINK by this task.
DLINK SHA256 89bf9d4e4e5acea3921642707c69a092f3717268061e0c77e24571aba310c302.

## Scope and evidence

Completed bounded host-tool provenance, KCC TLZ installation and
v257 halfword semantic/request evidence rebind. Other G2/G5 context,
ordered request and cost domains, remaining G3 generated-form evidence
and G6/G7 acceptance are open. No new GCC/backend or runtime archive
change, no KA10 work, no full cross-CPU sweep. 1379 testkit scripts,
zero ownership issues. No commits or pushes by this task.

Manifest PDP6-GCC-PHASE-G-HOST-HALFWORD-20261208-V339.json,
SHA256 92e0b10708bd682d667b3f0acebac0ff9e95c610d86d1f259d34cb8bacf2e152.
Evidence HOME/tmp/gcc-phase-g-tools-v339.W9BhqMhK; KCC backup
kcc-install/kcc-before-v339 under that directory. The manifest
records both external DLINK installation records and their evidence.
