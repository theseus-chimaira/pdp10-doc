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
Full isolated KA10 guest and optional mode3/transition pressure matrix
remain open. Installed V104 snapshot unchanged.
