# DSH parser arena reuse and heap pressure (V105-V108)

Private V102-derived minimal candidates, no new handwritten assembly,
unchanged language limits, stack reserve, pinned overlays and kernel ABI.
Use corrected V107 PROCINFO; see KERNEL/PROCINFO-STARTUP-BRK-20261208-V107.MD.

V105 read-only SIMH observer resolves the actual free-list BSS address
from exact folded code and validates stable allocator return boundaries.
No changes to guest registers or memory. V102 same pressure witness:
911 samples, peak raw BRK12883 = floor10240 + interactive426 + live1789
(including allocator headers) + free428, 37 holes, max hole14. At peak
428 words free, but none large enough for a wide argv allocation.
V105 local argv26 (two extra stack words, initial unchanged) does not
solve fragmentation, not selected. Its PS HALT was a kernel bug.

V106 upper-end free split preserves ordered free prefix and link,
changes allocator TEXT262->261, initial10233->10232. Native matched
GCC/KCC SIMH/AAP 8/8 boundary tests including non-exact split and exact
coalescing; AAP GCC3406->3411 and KCC4184->4190 (whole fixture).
Real pressure peak12854, live1789/free399,35 holes, VM13312, PS13312.
Both full178/178 suites CLEAN. Small qualified private alternative,
not combined with V108.

V108 starts from V102, not V106. On successful complete evaluation,
return dead body to the existing script token pointer with counters
reset. Do not trim that reserved extent before evaluation. Next lexer
append overwrites dead payload; ordinary grow retains capacity.
Active ancestor bodies are still independently owned; nested SOURCE
borrows the empty workspace, initializes and frees it at file boundary.
Stored function definitions copy their body. Error paths free failed
bodies and ordinary script cleanup releases cached extent. No new
state word. Executor4821->4818 TEXT, initial10230.

| Pressure witness | V102 | V106 | V108 |
|---|---:|---:|---:|
| Initial linked words | 10233 | 10232 | 10230 |
| Raw BRK peak | 12883 | 12854 | 12497 |
| Live heap incl headers | 1789 | 1789 | 1814 |
| Free heap at peak | 428 | 399 | 17 |
| Free extents | 37 | 35 | 3 |
| Rounded VM peak | 13312 | 13312 | 13312 |
| PS after pressure | 13312 | 13312 | 12288 |
| Absolute observed SP | 9962 | 9962 | 9959 |

V108 561 stable heap observations, no invalid markers. Net raw peak
-386, free -411, live +25. Largest observed growth remains wide argv
288 words. Raw shortfall209 to12288, rounded shortfall1024. PS passes
but real runtime gate still FAILS. Ordinary full-suite PS11264.
No-reload exact oracle on V102/V106/V108:2343 startup words,25 reads,
one interactive lifetime,9/9 probes each, CLEAN. V108 additionally
18/18 uninstrumented GCC/KCC pressure probes. V106 and V108 each
356/356 full live tests with source-built V107 GCC/KCC kernels CLEAN,
including nested source, stored functions, jobs, shared stdin READ.
V108 chosen as next private development candidate; not general
worst-case proof. Retained capacity can hold unused words after a long
command; qualify alternating long/short lines, allocation failure,
full occupancy/pressure and maximum nesting. No whole-shell timing
claim from these tests. V106 native fixture small speed cost disclosed.

Exact source rebuild and independent frozen-input replay match all
four hashes for each V106/V108 pair. Testkit experiments
`daimos-dsh-heap-link-20261208-v108.py` accepts V102 full input,
host dlink,106|108; `dsh-v106-replay-20261208` and
`dsh-v108-replay-20261208` retain exact emitted input changes.
V108 normal DXR 2d025151a9d399e75678db7596bbad7e6bef0c266574e10e50d4f9b6d86a37a1
bundle ddab83543e3678810c5edcbdcb00041a2fe523e103267ba94ef83eebe4165fd4
STRIP DXR 69cb6126f2ff96455cd749b888c1c645b6c1bc72c953595c06cabf4966a5a925
bundle 159d0bdd135ffb9ca4604bc536cc3d8b9a0a8f4034a239ff1491f8f02696fb24.
Evidence HOME/tmp/procinfo-v107.o1fbNE, dsh-heap-upper-v107.XkWcvK,
dsh-heap-source-v106.7t0dmq0e, dsh-heap-source-v108.y87b66p8,
dlink-strip-dsh-v76.fv9cmvmq, dlink-strip-dsh-v76.cm0ni49t,
dsh-v106-replay.0aj_utos, dsh-v108-replay.es1mqdja,
edcore-dsh-live-v4-gcc-off.eKtfKM,.M1tQ0B,.RCWpv5,.MGPGa6,.1Irh8h,
kcc-off.cNZMlI,.Dw0rJ0, gcc-off.gTZ4vf,kcc-off.hJ0IrA.
Installed V104 snapshot unchanged. No commit/push/install of V107/V108.

## V204 production integration (2026-12-09)

Completed source arena reuse is integrated into the regular DSH.
See DSH.MD V204 for actual production sizes and functional pressure
results. Historical V108 raw BRK and fragmentation measurements
are not current production high-water evidence.
