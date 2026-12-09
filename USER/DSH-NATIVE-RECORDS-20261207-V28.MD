# DSH: native packed record primitives and exact BRK observation (v28)

This dated report records its own revision and test scope, not the current
DSH status. Current state: DSH.MD. Open implementation work: DAIMOS TODO_USERSPACE.MD.

V28 replaces the portable record pack/size/unpack implementations on
GCC/PDP-6 with native leaf routines using BLT, bounded signed IDIVI,
zero padding and sparse mask flags. It adds a shared forward record
copy/count routine for function cloning and live payload compaction.
The portable implementation remains the host reference. No record
layout, syntax, capacity, heap policy or overlay transition changes.

| Profile | V27 initial words | V28 initial words |
|---|---:|---:|
| Monolithic minimal | 12736 | 12675 |
| Overlay minimal | 12953 | 12892 |
| Standard all features | 14132 | 14071 |

Private GCC v248 matched builds. 61 words saved in each profile;
parser/window/bundle unchanged (2016/2020/2408 words). Rounded initial
extent 13312. Native copy uses only forward, disjoint or lower-address
ranges; the caller owns the source and destination. Native routines
have no own stack frame. Record fixture with all 1040 length/mask cases,
count-only and disjoint/overlapping/identity copy, guard and roundtrip
checks passes host/SIMH/AAP. Earlier v28 pack/unpack parser matrix and
final host AST/grammar/expansion/RUN/startup regressions pass.

The private v28 observer reads the process u-area BRK floor/end using
matched kernel map and proc.h. It validates the floor, extent and APR
rounding before reporting a rising BRK maximum. No production simulator
change. In the matched 33-probe expansion workload, v27/v28 each reach
logical VM 14336 words, BRK floor 13312, max BRK 13633 (321 heap words).
No invalid BRK or stack-range report. 33/33 each, D6FS CLEAN. This
measures logical BRK, not allocated payload or physical peak RAM.
No stack/heap pressure or tape acceptance claim. No new toolchain
fault, install or commit. P1.2 has an implemented and qualified data
format but further resident reductions remain open.

Evidence under HOME/tmp:

    dsh-native-record-v28.7C2MIs
    dsh-packed-records-test-v27.3gMDnz
    edcore-dsh-live-v4-kcc-off.R9VfZ0 (v27)
    edcore-dsh-live-v4-kcc-off.XxOwyb (v28)

Observer: daimos-testkit/tests/validation/daimos-dsh-vm-observer-20261207-v28.py.
