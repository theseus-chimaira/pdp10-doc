## V20261211.35-P1 - Merged production baseline

The operator approved V35 for local production. Preserve the newer
V345-V350 PI-safe scheduler/wait transactions rather than the older
V29 unlink/event wake. New merged-source fixed PDP-6 9552 / KA10 9568;
9216 gap 336/352, strict 8141 gap 1411/1427. PDP-6 configured lowmem/full
resident 17761/24007. Six builds, minimal 32K guest (133 words beyond
unchanged boot reservation), V349 policy/19 mutants, V345/V348/V349/
V350 native control pairs and the updated native event/WAIT, scheduler,
VM and FILE regressions pass. V347 historical leaf no longer exists;
V348 covers its successor. Production P10FOLD min1 default. Isolated
V35 figures below are historical measurements, not merged results.
Full 0.9 release/pressure and alternate-host verification remain open.

## V20261211.35 - Improved host folding selection

Qualified V35 host P10FOLD with KCORE_FOLD_MIN_V20261211_35=1 saves
71 fixed words through 42 folds, versus previous 54 through 26.
Fixed PDP-6 9451 / KA10 9467, -17 each; GE MRES -2; configured
lowmem/full resident totals 17681/23927 (-19). Real 32K guest passes
with 124 words beyond unchanged boot stack reservation. Remaining
9216-word gap 235/251, strict 8141-word gap 1310/1326. No kernel
assembly, KINIT, DATA/BSS changes. All six builds and native folded
fixture both CPUs pass, existing relocation/plan controls retained.
Use new isolated host tool and explicit min1; default 2 protects
older installed tool configurations. Fold mode stamp prevents stale
plans. Installed tools unchanged; full guest pressure, alternate-host
reproducibility, timing and watermark remain open.

## V20261211.34 - Shared six-register return and folding experiment

RUN, VM relocation and FILE getpath normalize local frames before
entering the common AC10..15 return tail. FILE walker uses a contiguous
AC10..16 save layout and the existing seven-register return. Local
scratch offsets, peak frame allocation, caller return and public ABI
are unchanged. Fixed KCORE -8 words (9468/9484), no DATA/BSS, KINIT or
MRES change. Configured lowmem/full resident totals 17700/23946 words.
All six builds, native register frame tests on both CPUs, relocation
and FILE walk regressions, and minimal 32K guest pass. The latter
has 103 words beyond the unchanged boot stack reservation. Full live
RUN, KA10 guest, timing and watermark remain open.

Existing P10FOLD on identical V33 inputs: minimum run 1 produces
23 folds saving 33 words, versus 26 folds saving 54 words at minimum
run 2. Retain minimum 2. The group selection strategy is a candidate
for further research, not a reason to weaken relocation or implicit
skip-edge safety. No toolchain changes.

## V20261211.32 - Intermediate milestone and reduction inventory

V31 fixed PDP-6 9606 / KA10 9622; V32 9494 / 9510 after relocating
PROCINFO to pinned MonitorFS. Intermediate target 9216 fixed words
on both CPUs; strict endpoint below 020000 remains unchanged
(8141 linked words from base 062). Remaining intermediate gap
278/294. Lowmem configured KCORE+MRES 17726, full 23972; these are
not physical peak installed RAM. Real minimal 32K guest PASS with
77 words beyond the unchanged boot stack reservation. The earlier
permanent-residency gates below are distinct and not relaxed.

The completed V31 review found diminishing returns: last seven
passes saved 183 words. Estimates before V32 (overlapping, not
additive): register/stack frames 20-50, error/return 20-40, packed
fields 15-40, scans 20-50, redundant checks 30-70, appropriate MRES
50-200. V32 realizes 112 fixed words from the last category at +1
combined resident cost. Future opportunities are whole-subsystem
register conventions, shared syscall/provider frames, relocation-safe
folding, state-machine/resource ownership simplification, and Policy
where appropriate. Mandatory EXEC/RUN remain fixed. AAP execution
analysis after 9 Kiwords must correlate traces to linked addresses,
check register lifetime, memory traffic, stack and instruction cost,
and cross-check static invariants and hardware semantics. Unexecuted
paths are not proof of dead code. No emulator-dependent kernel changes.

## V20261210.11 - First structural redundancy reductions

The isolated candidate eliminates the unused packed SIXBIT name/path
setter and applies the existing relocation-safe P10FOLD pass to the
fixed handwritten object set, excluding the absolute low-core decoder.
The decoder remains at 000062 through 000146 octal. The linked folding
plan saves 86 fixed words (previously 68); removal and folding together
save 35 words. The existing folded/unfolded test confirms the total.

The node and mount PURE ownership guards now share one process-table
traversal. SIDL state is examined before UAREA credentials, and stable
owners still choose their resident or saved executable backing record.
The original absent staged record-table behavior is retained: mount
queries fail closed, and node queries first compare the staged fifth
mount bit. The separate in-flight reservation checks retain their
provider/mount/index and public mount identity semantics. This saves 42
additional fixed words, at the cost of two more transient stack words
for mount scans and query-kind branches. Execution timing is unmeasured.

| Configuration | Before | After |
| --- | ---: | ---: |
| PDP-6 GCC fixed | 10834 | 10757 |
| KA10 GCC/KCC fixed | 10850 | 10773 |
| PDP-6 lowmem fixed+configured MRES | 18490 | 18413 |
| PDP-6 full fixed+configured MRES | 24686 | 24609 |

All counts are decimal words. MRES package sizes are unchanged. Strict
8K deficits are 2616/2632 words. The normal 32K image again fits with
16 words beyond the unchanged 0400 stack reserve; the actual minimal
D6FS/TTY guest passes. KINIT was not changed. Native staged/stable owner,
missing table, write guard, mount guard, reservation, FULL and FILE
walk tests pass, including negative controls; 32 native staged cases
and seven rejected mutations. Both CPU/compiler builds, full compressed
stream and swapless RAW link pass. Stack-watermark, wider lifecycle
and full userland qualification remain separate. This is a candidate
measurement, not release acceptance.

# Historical low-memory and permanent-residency audit

The following November 21 measurements and strict 8K size target are
historical. The December 11 scope decision in STATUS/SCOPE.MD retires
the 8K/9K size-only objectives, retains the approximately 9.5 KW fixed
KCORE baseline and requires the independent 32K kernel-only regression.
The strict 8K link-end checker remains available for explicit historical
size comparisons; it is not the current production acceptance criterion.
Keep architectural and live RAM limits separate from linked size.
The October 27 strict-size and failed full-32K-login report is preserved
in DAIMOS Git `ea8da78917f81e9aa40c7162b53a21688a06f00d`, path
`design/p0-strict-32k-gates-20261027-v474.md`.
It is not a current failure measurement or a full 32K acceptance claim.

Date: 2026-11-21. DAIMOS source `ecfbe674` (includes the PI6-safe
MM relocation and current-KCC DSH size recovery). Measurements use
fresh, isolated builds; unrelated working-tree edits were not staged.

## Three independent limits

1. The `kcore-32k-gate` target (`system/boot/pdp6/image/
   check-kcore-32k-v1.sh` at that historical revision) required a GCC
   `BOOT_PROFILE=lowmem` KCORE map with `__kcore_low_end` strictly below **`020000`
   octal (8192 decimal words)**. This is the KCORE endpoint limit,
   not the amount of installed physical memory.
2. `report-permanent.sh` separately requires the highest KCORE+MRES
   resident address to be strictly below **`040000` octal (16384
   decimal words)**. It accounts for resident module text, data and
   BSS, not disposable KINIT packaging metadata.
3. The 32K hardware profile has **32768 decimal physical words**;
   it does not relax either lower-address residency constraint.

## Fresh low-memory GCC result

Command: `make -C system/boot/pdp6 kcore-32k-gate`
with `BOOT_PROFILE=lowmem`, `BOOT=dsk`, `ROOT=disk`,
`COMPILER=gcc`, `PDP10_PREFIX=$HOME/cross`, and a fresh isolated
`BUILD`. The build/link succeeded; the mandatory gate failed:

```
KCORE 32K FAIL: end 024451 >= 020000 (must be strictly below)
```

The KCORE endpoint `024451` octal is 10537 decimal, **2345 words
over** the strict endpoint. `dxrcheck` reports image `023754`
octal and BSS `000415` octal. The KCORE fold plan already uses
`p10fold -m 2`; lowering the threshold to two is not a new
optimization opportunity. The previous PI repair's +28 native
object text words do not explain the much larger baseline gap.

## Separate 256K full-profile accounting

The KCC 256K physical-compaction build uses `BOOT_PROFILE=full`;
it must not be confused with the GCC low-memory link. For its
disk-root resident package set, with DTFS omitted and BLOCKSET
included only in the multi-root comparison, the resident report
shows KCORE `024644` octal (10660 decimal), KCORE+MRES
`050355` octal (20717 decimal), permanent last `050434` octal
(20764 decimal). Its strict single-root permanent-address result
is **4381 free-word units over** the `040000` ceiling; multi-root
is 4414 over. This full-profile measurement is diagnostic, not a
claim about low-memory resident package totals.

The largest individual full-profile MRES residents include DTFS
2808 words (omitted for disk-root), D6FS 2184, MEMFS 1854,
SWAP 1796, and MONITORFS 1592. Removing any mandatory provider
to make the gate pass would be a feature regression, not a valid
optimization.

## Historical optimization direction

The following was the November 21 plan, not an active backlog. Keep
the three limits distinct. Profile the low-memory GCC KCORE object
and linked symbol ranges, then prioritize duplicate code
and real instruction reductions in large mandatory paths without
removing functionality. Rebuild the exact `kcore-32k-gate` after
each candidate; preserve the independent 256K KCC ROOT/DSH/CLEAN
and physical MM compaction acceptances. This audit changes no
kernel code or memory limits.
