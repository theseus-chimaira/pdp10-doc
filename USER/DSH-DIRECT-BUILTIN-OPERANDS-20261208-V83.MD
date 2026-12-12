# DSH direct builtin operands and bounded executor (V83)

Private V82-derived minimal candidate. The executor now borrows its
own validated plain counted argv for CD, RETURN, EXIT, UMASK, SHIFT,
WAIT, FG and BG. JOBS no longer passes an unused operand vector.
The numeric parsers share the V74 raw numeric parser (u_s6_uint),
retaining the decimal prefix bound and three-octal-digit restriction.
CD passes the existing counted path directly: native syscall holds VM
mapping, file_walk_path_at bounds the count and reads components only
within it. No kernel changes. SET/EXPORT/UNSET/READ/ALIAS/UNALIAS retain
the existing fixed-object variable and alias API; materialize only
needed operands, not two eagerly decoded argv objects. Three fixed
locals instead of four; no reinterpretation of external worker input.
No change to the known regular-file READ defect.

The private IR validator uses signed internal extents/counters after
its unchanged unsigned public length guard (<=528 words); header
fields are masked and each recursive child span is bounded by the
remaining body. Retain all type, context, count, record-mask and
partition checks, both decreasing node/record budgets. Also bound
assignment scans, PATH search, and script token/index/extent loops.
The first hosted build warned about a signed/unsigned flags comparison;
explicit unsigned conversion reproduces the exact already linked DOBJ.
No compiler fault. Native private dsh_s6_eq_text uses two byte pointers,
ASCII a..z folding, full significant characters and a terminal NUL
check, rejecting invalid lengths >64 as before. 28 TEXT, no stack.

| Measure | V82 | V83 |
|---|---:|---:|
| Executor TEXT | 5214 | 5167 |
| Fixed builtin local frame | 60 | 44 |
| dsh_s6 TEXT | 132 | 115 |
| Image octal | 017425 | 017323 |
| BSS octal | 003762 | 003762 |
| Initial VM words | 11031 | 10965 |
| PS logical VM | 12288 | 12288 |

Initial deficit725 to10240. Since V81 -98, V54 -1060. No new parser
window reduction (1809), resource limit or stack reserve change.
Direct-only executor5208, validator5193, bounded5167. The alternative
raw slice/find variant5166 would extract 63 additional TEXT words;
not selected. Private linker/overlay control byte-identical input
confirmed before transformation. Both normal and STRIP overlay pairs
validate; equal size, different archive order/identity as V82.

## Qualification

Native GCC/KCC SIMH text equality all 65 lengths and all 512 possible
C characters against every SIXBIT digit, case folding, dirty tails,
null and invalid-length checks PASS. Full parser test matrix linked
with the actual V83 executor validator extracted verbatim: 166867
host cases, 32955 parsed, 59909 subtree relocations and 362773
negative checks; GCC SIMH/AAP PASS. Matched whole parser fixture AAP
2095996->2086952 instructions (-0.43%); not whole-shell timing.
Normal/GCC-kernel and STRIP/KCC-kernel full minimal each120/120,
both CLEAN, PS12288 not high-water proof. Native KCC shell, standard,
full pressure, startup-only I/O observation and integration remain open.

## Alias storage research, unselected

Current fixed aliases require24 payload words plus allocator overhead.
Two exact counted records require2+ceil(name/6)+ceil(value/6), at
most14 for the existing <=64-character assignment. Packed variant
5274 TEXT; bounded5265; always-allocate replacement5253 vs5214
control. Extra code offsets static savings. Always allocate also
adds transient demand. A single original NAME=VALUE record with name
length in LH and total length in RH would require at most12 words;
compiled executor5241 excluding additional shared prefix compare and
range output entries, which were not implemented. This is potential
heap saving only, not a linked size/pressure/behavior result. Keep
source diffs in testkit, revisit with actual lifetime/heap measurements
and direct builtin operand changes. Do not adopt unqualified variants.

Exact replay in testkit dsh-v83-replay-20261208: three changed assembly
inputs layered over V79/V81, real KCC libc archive, rebuilt host DLINK,
normal and STRIP verified separately against original hashes. Replay
PASS, no original scratch dependency. Matching tools still required.
Normal DXR 2b1ad52ca585822e9ef085c09d04c85c3bff5ae490692859759be858c0c60849
Normal bundle 9b26f9d9a776987131cd312cd7781bc80f6f75e67eab5029b671971ccd1bdb0d
STRIP DXR d824f04874f8506335e21ffa4b7183e3399efb383b6d66f2e46f9b1eb55280d4
STRIP bundle ab4e0f1c90bb67f16c0db58e777ae0fdfa6644039a4442271b4d1dd9f8cd2e5b

Testkit daimos-dsh-executor-20261208-v83.c, associated link,
validator and eq-text tests, alias source diffs. Evidence HOME/tmp/
dsh-builtins-v83.EaSOWj, dsh-alias-v83.wwRk6G,
dsh-executor-link-v83.c_t_d1ge, dlink-strip-dsh-v76.brz_jgz9,
dsh-validator-test-v83.OSqQXN, dsh-eq-text-v83.adMLQf,
edcore-dsh-live-v4-gcc-off.BC222W, edcore-dsh-live-v4-kcc-off.BzaMrW,
dsh-v83-replay.l4pinw1_, dlink-strip-dsh-v76.7uzmqc4d.
V54 remains accepted. No install or commit.

## V201 production integration (2026-12-09)

Direct counted operand handling is integrated into the regular DSH
executor, including the later loop-control builtins. See DSH.MD V201
for production measurements and qualification. V83 private-shell
measurements remain historical.
