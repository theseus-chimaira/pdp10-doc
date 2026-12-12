## V20261212.16 - Physical MEMINFO accounting

MEMINFO `process_words` now sums allocated MM_TYPE_PROCESS and
MM_TYPE_PACKED_PROCESS descriptor spans, plus published process
u-areas. The MM table is authoritative for physical user ownership;
logical VM lengths and VM_SPACE_NONE no longer participate in this
sum. A RAW source and an allocated restore destination both count
while both exist. Other kernel-dynamic allocations, including any
unpublished u-area, are not included. PROCINFO `words` remains the
logical VM length; no change to its COMM or scheduler-state semantics.
FREE UNACCOUNTED remains the arithmetic remainder, not allocator free
core. The nine-word MEMINFO ABI and existing output names are unchanged.

The process-slot/u-area scan and one MM-table scan preserve the prior
PI6 enable state and leave device PI enabled. No blocking operations
occur within the scan. No persistent counters, ownership registry,
extra stack allocation or new Policy are introduced. The existing
fixed KINIT/MINIT patch points remain intact. Linked KCORE PDP-6 GCC
9552 -> 9561, KA10 KCC 9568 -> 9577 words; BSS unchanged on both.
No MRES source changes. The fixed-span numbers are not whole-system
RAM totals.

Source-linked native resident, packed, simultaneous RAW/destination
and zero-user-extent cases PASS on PDP-6 SIMH/AAP and KA10 SIMH.
The V1672 test entry selects the current full syscall test plus the
V107 logical PROCINFO regression, retaining the historical test for
older source. A normal GCC 96KW D6FS PDP-6 guest passes MEMSTAT, FREE
and PS; PROCESS-WORDS 19416 = 3072 INIT + 12288 DSH + 3072 MEMSTAT
+ 3*328 published u-area words. FREE's smaller APR reduces its own
contribution by 1024, yielding 18392. PS retains logical VM lengths.
Man pages agree with the new accounting semantics. Synthetic RAW
cases do not establish physical DROP/RESTORE of LOGIN; this scoped
accounting change does not enable RAW PURE or modify its policy.

## V20261211.32 - PROCINFO diagnostic placement

The existing read-only PROCINFO body resides in pinned MonitorFS MRES
export 13; fixed sys_procinfo gateway is bound during MINIT, refuses
before installation. No change to public availability after boot,
startup-floor, bounded counted record, transition, or zombie checks.
MEMINFO stays fixed because KINIT patches its resident-word immediate
and MINIT patches the optional MEMFS call. Native v107 on PDP-6
SIMH/AAP and KA10 SIMH including old-code negative control PASS;
v1672 native accounting and both unsafe mutants PASS; real minimal
32K guest exercises installed PROCINFO and fixed MEMINFO. Fixed KCORE
-112 (9494/9510), MonitorFS +113, combined resident +1. The unchanged
32K boot stack reservation has 77 additional words. Full pressure,
timing and stack watermark remain open.

## V20261210.21 - Compact information queries

PROCINFO uses direct parent/state byte extraction, rejects negative
slots and shortens the basename scan without changing startup bounds
or COMM fallback semantics. MEMINFO shortens the FILE count loop.
Information object TEXT 173 -> 169 words, no DATA/BSS. Existing v107
native PDP-6 SIMH/AAP and KA10 tests plus old-code BRK negative control
pass. Full live MEMINFO regression not rerun. V21 overall fixed KCORE
9995/10011; 11 linked words saved, MRES/KINIT unchanged.

# PROCINFO startup identity after BRK (V107)

The V105 local ARGV26 and V106 upper-end heap-split DSH experiments
reproduced a kernel HALT at PC000000 during PS after the V103 legal
pressure workload. Unchanged V102 survived with a corrupt COMM field.
The failure is independent of the allocator layout: sys_procinfo in
system/kernel/proc/syscall_info.s derived startup metadata from the
current rounded VM extent minus02000. BRK changes that extent but
retains the startup area at the original floor minus02000.

RUN, initial context construction and EXEC commit already seed
PROC_BRK_OFFSET0507 with floor,,current. V107 reads the floor from the
stable U-area; verifies UAREA and no TRANSITION (including optional
escrow), aligned floor within VM, physical bounds, argc/envc limits,
logical argv[0] after the pointer table, and full counted record within
the original startup area. Invalid/unavailable data returns USER;
trailing slash also returns USER rather than a zero name. The existing
SWAPPE/INIT and zombie logical-size rules remain. No ABI or per-process
field change, no new handwritten C-to-ASM conversion. The existing
PDP-6 contiguous-core backend assumption remains; full alternate
architecture/optional PURE qualification is not claimed.

Source-linked native fixture tests 16 cases (including FREE refusal),
initial/grown/shrunk image identity, malformed counts/pointers/extent,
empty basename, transition/no-uarea/swapped/zombie descriptors and
result canary. PDP6 SIMH/AAP, KA10 SIMH PASS; old exact eeaabe7c source
fails case2 (wrong COMM after growth) as expected. Testkit
`tests/validation/daimos-procinfo-brk-20261208-v107.{s,sh}`.
Initial test fixture had invalid octal operands and comma-separated
.word expressions; corrected before native execution. Not a tool bug.

Fresh regular source-built GCC and KCC full96K disk-root images:
actual syscall_info TEXT123->173, +50, zero DATA/BSS. Linked totals
include unrelated source/toolchain evolution since V91; do not infer
exact net KCORE growth from those whole images. Actual V102, ARGV26
and upper-split normal/STRIP pairs, same V103 workload each compiler,
54/54 PASS CLEAN and exact PS COMM DSH. Old failing V105/V106 layout
HALTs absent in all six runs. Initial repack failed because the native
DAS path was not available at the new build-local default; symlink to
the selected built native DAS fixed the test fixture, no OS bypass.

Evidence $HOME/tmp/procinfo-v107.o1fbNE and procinfo-brk-v107.V6fFnM.
Six completed EDCORE live runs: gcc-off.kNLUHw, kcc-off.SrsouH,
gcc-off.NRpyzj, kcc-off.2ltaRE, gcc-off.Q0FB4E, kcc-off.x1Bbeg.
Full isolated KA10 guest and optional RAW PURE transition pressure matrix
remain open. Installed V104 snapshot unchanged.
