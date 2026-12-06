# DAS native overlay assembler V3: user budget and measured RAM
2026-12-06

## Completed scope

The V3 experimental assembler retains one process, one persistent context,
five immutable overlay payloads and one replacement window. SET/EQU
assignment processing and SET-sensitive literal canonicalization now
belong to the cold leaf. The layout, encoding and finalization stages use
typed request blocks. The ordinary literal path is an exact copy if no
SET symbol has yet been defined in layout, or if completed layout had
no SET definitions at all. The staged context retains that whole-layout
fact separately from the replay's reset set_serial. Do not infer this
fact from the replay counter alone. Legacy native and host modes preserve
the original implementation. A cold-load failure must not be interpreted
as a failed literal canonicalization and silently use the original
spelling: the resident gate now terminates on such loader failures.
Fatal failure scratch-file deletion still needs qualification.

Build with make native-overlay-bundle-v3 PREFIX=$PDP10_PREFIX.
The versioned output directory contains das-overlay-v3.dxr and
overlays/DOVL01. The packer now accepts --max-user-words; generic
default stays 16384, V3 explicitly enforces 15360 at initial and
final link. V2 is rejected by the stricter gate. No production
installation or change to KCORE, DAIMOS mount configuration or syscalls.

## Static sizes

Decimal 36-bit words, same KCC/DAS/DLINK flags as V2.

| Component | V2 TEXT | V3 TEXT |
| --- | ---: | ---: |
| Resident stage | 2076 | 2076 |
| Loader object | 517 | 517 |
| Layout | 11292 | 10271 |
| Preparation | 1903 | 1905 |
| Encoding | 11280 | 10379 |
| Finalization | 9068 | 8562 |
| Cold | 6390 | 10004 |

All five overlays are TEXT only and fit a 10512-word window, 133 words
above largest payload. Bundle 41145 words; fixed logical base 007316.
Linked resident 2802 initialized + 972 persistent BSS + 10512 window +
1024 stack + 16 origin = 15326 logical words, rounded to 15360.
Legacy native and direct reference image sizes unchanged from V2.
The 15K gate reserves one allocation quantum for non-user costs.

## Physical allocation and stack evidence

DAIMOS PDP-6 vm_space_create rounds to 02000 words. proc_run allocates
a separate 0510-word (328 decimal) u-area, MM type 3, owner 01000+slot;
the user extent is MM type 1, owner slot. Therefore V2's directly
owned memory was 16712 words, exceeding 16384 before scratch storage.

On clean DAIMOS 5ddb81d3, the standard unmodified installed SIMH
guest passed five V3 assemblies and independent word-file comparisons
using a writable disk-backed /WORK test directory. Trace breakpoints
are after the actual MM insertion commit (verified against linked
machine words). Filter user-mode PC collisions by SIMH USER flag.
85 committed inserts, 318 rejected user PC hits; five 15360-word target
VMs, matching 328-word u-areas, no extra committed extent while target
slot 5 executed. This is measured allocation evidence, not merely
a DXR header calculation.

A separately built test-only SIMH from the working sims source
(264563e, with preexisting dirty CPU changes; exact source hash and
compiler command retained) adds a read-only observation hook at normal
instruction boundaries. It identifies the actual active DAS VM by the
resident manifest identity, samples AC17, and scans MM extents for
VM/u-area ownership. The installed simulator/source is unchanged.
The observer also scans at kernel boundaries, so transient descriptor
copies could conservatively overcount, not establish a general allocator
invariant. In this workload every observed owner peak is exactly 15688.
The independent committed-insert trace confirms no additional allocations
from that slot. Seven assemblies and independent comparisons passed;
101 committed inserts, 318 user-PC collisions filtered. No observer
bad flag. Maximum includes initial argv/env startup occupancy.

| Case | User stack words | User instruction boundaries |
| --- | ---: | ---: |
| SIMPLE ASCII7 DXR | 640 | 662870 |
| MACROS S6REC DXR | 569 | 5518309 |
| LITERALS ASCII7 DOBJ | 638 | 830317 |
| FORWARD S6REC DOBJ | 749 | 4092076 |
| WORD36 S6REC DOBJ3 | 572 | 617046 |
| SETMIX S6REC DXR | 753 | 4373269 |
| SETTEXT S6REC DXR | 753 | 4437618 |

Direct owner peak: 15360+328=15688 words. Remaining budget 696.
Max observed user stack 753/1024, free 271, post-startup growth 705.
The counts are normal instruction boundaries, not complete PDP-6
hardware cycle counts or a V2/V3 runtime comparison. These measurements
do not establish worst-depth nesting, all input sizes, async transitions,
or attribution of every shared preallocated kernel buffer.

## Critical backing constraint

Default FSTAB mounts MEMFS at /TEMP. DAS currently places private
scratch files next to its output, so that path can allocate actual
RAM for scratch and results. The prior V2 guest trace on /TEMP showed
1024-word MEMFS extent insertions (MM owner 011) while the assembler
ran. A single additional such chunk would exceed even the V3 remaining
696-word budget. This is not a cache accounting exemption. V3's measured
15K+u-area result is conditional on disk-backed scratch and output.
The /WORK directory was added only to private test media; no mount,
kernel or production policy was changed. Do not advertise unrestricted
16K acceptance, use RAM-disk spill as a loophole, or retire the legacy
installation yet. Design explicit disk-backed scratch policy, handle
RAM-backed output attribution separately, qualify worst-case input,
backing lifetime, preemption, swap/compaction and failures.

## Tests and reproducibility

34 host native differential cells, 68 byte comparisons, including
SETMIX/SETTEXT across ASCII7/S6REC and DXR/DOBJ. Initial mock failures
were stale window capacity and the mock restricting children to
layout only; corrected fixture, not assembler semantics. Host fast
suite and manual validation pass. Final repository build is byte
identical to tested candidate. Earlier attempt to reuse dirty guest
media failed during boot; fresh private builds pass. The initial
observer build incorrectly parsed shell backticks from the SIMH make
recipe; preserve shell recipe semantics for the successful build.

Testkit tests/validation/das-overlay-physical-20261206-v1 contains
trace-boot-v1.py, verify-trace-v1.py, stack-observer-v1.py, differential
runner, SET fixtures and strict static gate negative control. Existing
overlay guest runner accepts TRACE_MM=1, DAS_GUEST_OUTPUT_DIR=/WORK,
EXTRA_SET_CASES=1 and SIMH_PDP6 for independent observation. The
fixture preparer accepts EXTRA_SET_CASES=1. Use clean DAIMOS reference
and fresh build/media for each run. Current dirty DAIMOS checkout was
not qualified. No installation or commit.

Evidence:
/home/theseus/tmp/das-physical-20261206-v1.5q47XI
Final bundle:
/home/theseus/tmp/das-physical-20261206-v1.5q47XI/final-native-v3/overlay-v3-10512/bundle-v3.eI6M1K
Unmodified SIMH disk guest: candidate-guest-v1/guest-v1/run/.
Instrumented guest: stack-guest-v1/guest-v1/run/.
Stack verification: stack-verify-v1.log.
Host differential: host-test-v3.log; host fast: final-fast-v3.log.
Final SHA256:
das.c: 8adeca5cfa0f33c3fe77a04c63bb8c1d0880492ea33f6ceb1d59950a73486454
das_native_runtime.h: a18817bec417e68802a25a9feb54c98cf17b81e3c0b921b16ed7c3b1d481692b
das_overlay_pack_v1.py: cf26e4e7d0486685646a049176b740ca0d273cbdcc44fd6601025a4045418dd1
das-overlay-v3.dxr: dc7d3f4248889497b93b1523fdcd002f13a77bb35d765d006a6f7b374983eb0b
DOVL01: dd2ebebc282015d9818a60f9dea5a43708df01ca7cf02b080f34da0865c38730
