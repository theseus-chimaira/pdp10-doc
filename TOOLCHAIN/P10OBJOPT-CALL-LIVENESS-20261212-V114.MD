# P10OBJOPT call-boundary liveness V114

2026-12-12. Audit current GCC 3.2 PDP-10 backend, without modifying its
concurrent dirty checkout. flow.c marks regs_invalidated_by_call at all
CALL_INSNs; CALL_INSN_FUNCTION_USAGE supplies extra clobbers and argument
uses, not a smaller default clobber set. global.c allocation also uses
call_used_reg_set and REG_N_CALLS_CROSSED. Backend clobbered_regs derives
save set from regs_ever_live and call_used_regs. General per-callee
register summaries and allocator consumption not implemented here.

Use existing compiler-owned inline/liveness instead. Recompile frozen
V385 dsh_exec.c with installed GCC, same flags and original full
production frame/layout/fold recipe; mark five static small C leaves
always_inline. 8 group variants plus 5 individual controls; both
baseline DOBJ/DXR/map byte-identical. All 13 DXRCHECK and existing PURE
marker checks pass. No source body or ABI changes. Selected all-five
image10457 vs10487, BSS83, raw fold44 vs46, 14 direct call sites and
5 function labels eliminated. dsh_job_poll_one frame2->1,
dsh_job_find8->7, dsh_builtin_jobs4->3 (PUSH saves). Individual
job_status10482, tty_mode10483, argv_init10482, job_release10473.
Job-status preserves PURE skip10496 and retained geometry1792 at12KW;
all-five skip10368, retained1920, APR heap678->708. V112 image10481
remains separate preferred size candidate at previous PURE boundary.
No additive claim with V112. All-five depth12/12, profile56/56; status
profile56/56. CLEAN all. Existing V106 read-only observer rebound on
frozen V385 fixture and V363 SIMH source; depth VM14336 unchanged,
BRK13572->13541, SP11990 unchanged. No physical RAM, swap or timing
measurement. Observer lifecycle counts incomplete. Initial observer
build selected unrelated kx10 tree; corrected test working directory
only, retained original failure. Status profile used installed SIMH,
no bound observer. No new verifier or Policy; existing testkit probes
reused. No compiler, production source, installed tools or commit.
Before general per-callee optimization, check if existing Policy can
express closed calls and proven clobber contracts. Keep public ABI,
indirect and unknown targets conservative; integrate existing RTL
flow/allocation, not a global call_used_regs change.
