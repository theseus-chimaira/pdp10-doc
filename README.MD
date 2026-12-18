# PDP-10 AND DAIMOS DOCUMENTATION

Current architecture, native interfaces and source-qualified evidence
for DAIMOS and the sibling PDP-10 toolchain trees.

## Authoritative state and worklists

- DAIMOS/PROJECT-STATE.MD: concise current state and scoped acceptance.
- DAIMOS/TODO.MD and kcore-todo.md: open kernel/platform work.
- DAIMOS/KCORE.MD and SIZEOPT.MD: resident boundaries and RAM measurement rules.
- DAIMOS/TODO_USERSPACE.MD: sole userspace/native-toolchain roadmap.
- DAIMOS manuals live under userland/manual, not in this repository.
- daimos-testkit: OS and guest-native integration tests and evidence.
- pdp10-testkit: standalone compiler/assembler and ISA tests.

Dated reports describe their tested revision/profile, not current worklists.
Superseded plans, chronological PROJECT-STATE diaries and transient
handoffs belong in Git history. Update current state in place; preserve
durable ABI contracts and source-qualified acceptance evidence.

## Reference index

| Area | References |
| --- | --- |
| Boot | [BOOTINFO](BOOT/BOOTINFO.MD), [DBOOT](BOOT/DBOOT.MD), [S1CFG](BOOT/S1CFG.MD), [RESCUE](BOOT/RESCUE.MD) |
| Kernel and storage | [KERNEL/](KERNEL/), [memory management](KERNEL/MEMORY-MANAGEMENT.MD), [D6FS](KERNEL/D6FS.MD), [BSTORE](KERNEL/BSTORE.MD), [BLOCKSET](KERNEL/BLOCKSET.MD), [LOGSTORE](KERNEL/LOGSTORE.MD), [DECTAPE](KERNEL/DECTAPE.MD) |
| Hardware | [HARDWARE/](HARDWARE/), [AUXCPU](HARDWARE/AUXCPU.MD), [Type 340](HARDWARE/TYPE340.MD), [color scope](HARDWARE/WCNSLS.MD), [DECtape controllers](HARDWARE/dectape.md) |
| Toolchain | [TOOLCHAIN/](TOOLCHAIN/), [C language](TOOLCHAIN/DAIMOS-C-LANGUAGE.MD), [call ABI](TOOLCHAIN/DAIMOS-CALL-ABI.MD), [data ABI](TOOLCHAIN/DAIMOS-DATA-ABI.MD), [native KCC source](TOOLCHAIN/KCC-NATIVE-SOURCE.MD) |
| Tools | [TOOLS/](TOOLS/), [DAS](TOOLS/DAS.MD) |
| Userspace | [DSH](USER/DSH.MD), [DSH design](USER/DSH_DESIGN.MD), [SIXMD](USER/SIXMD.MD), [CONFIG](USER/CONFIG.MD), [self-hosting](KERNEL/SELFHOSTING.MD) |
| Scope and measurements | [STATUS/](STATUS/), [scope](STATUS/SCOPE.MD), [resident size](STATUS/RESIDENT-SIZE.MD) |

Historical design references: [ITS](ITS-LESSONS.md), [JOSS](JOSS-LESSONS.md),
[TS 1.4](TS-1.4-LESSONS.md). These are research inputs, not implementation
requirements. The unified TSFS target remains in KERNEL/DECTAPE.MD;
HARDWARE/dectape.md covers controller and transport behavior.

## Current boundaries (2026-12-09)

PDP-6 is the primary target. Scoped basic 64K KA10 ONESEG K17 is accepted;
full KA10 is post-0.9. GCC is the default PDP-6 cross compiler; KCC is the
independent and required native self-hosting compiler. Use source-matched
builds and tests. The canonical D6 block LZ/RLE codec and restricted MEMFS
XIP are accepted within their defined scopes. RAW PURE remains default-OFF;
mutable-memory compression (mode3) is retired.
32K kernel-only regression remains required; full 32K userspace is a
deferred size objective. No physical hardware test requirement.

Current open documentation maintenance is in [TODO.MD](TODO.MD).

## Consolidated subsystem references

- [KCORE acceptance](STATUS/KCORE-ACCEPTANCE.MD)
- [DSH implementation results](USER/DSH-IMPLEMENTATION-RESULTS.MD)
- [KCC implementation results](TOOLCHAIN/KCC-IMPLEMENTATION-RESULTS.MD)
- [DAS implementation results](TOOLS/DAS-IMPLEMENTATION.MD)

Original removed historical reports are preserved in the local Git
archive commit `b2aa438`, retained in the main branch ancestry.
GCC integration documentation is excluded from consolidation.

The dated [Toolchain consolidation V2213](TOOLCHAIN/PDP10-TOOLCHAIN-CONSOLIDATION-20261212-V2213.MD)
is a historical baseline, not the current installed compiler.
For subsequent releases and current optimization policy see
[GCC O2 results](TOOLCHAIN/GCC-PDP6-O2-OPTIMIZATION.MD),
[GCC Os results](TOOLCHAIN/GCC-PDP6-OS-OPTIMIZATION.MD) and the
[Phase H addressing policy](TOOLCHAIN/GCC-PDP6-PHASE-H-ADDRESSING.MD).
Check the actual installed tool identity and source before qualifying
a change; a dirty source checkout need not match an installed binary.
