# CAT native stream implementation and measured costs (2026-12-12 V2)

Resource measurements superseded by COMPACT-STREAM-UTILITIES-20261212-V3.MD;
the interface and V2 evidence below remain historical.

CAT V20261212-1 is the native word-stream and S6REC implementation.
The command manual is owned by DAIMOS/userland/manual/CAT.SIXMD.
Raw word copying is the file/pipe default; terminal output defaults to
S6REC decoding. Formatting is streaming, using 16-word input and output
buffers. There is no utility heap allocation or line-sized buffer.
The shared short-option scanner, decimal formatter and complete-word
write helper are reused. No new kernel interface or Policy mechanism.

## Native acceptance

Source-built GCC and KCC executables each passed 21 CAT-specific SIMH
probes (26 including fixture checks) on a qualified 96KW PDP-6 GCC
kernel/V385 DSH fixture, with CLEAN D6FS shutdown. The 21 source-linked
host command cases, three V1814 streaming groups and SIXMD check passed.
These are not full 0.9 or 32KW system acceptance tests.

## Matched native resource profile V2

Reuse the V28 read-only instruction/VM observer, extended to bind two
unrelocated immutable words in an ordinary DXR2 to the matching image.
The three signatures were compared against 104 plain fixture/candidate
images; only the expected old CAT (including its duplicate), GCC CAT
and KCC CAT matched. The seven observed launches matched the test order.
No production simulator, guest kernel or executable was modified for
the measurement. The testkit owns the profile driver and observer.

Input: 65 S6REC records, one 1000-character line and 64 100-character
lines, totaling 1320 words. Numbered/marked output totals 1385 words.
Read from D6FS and write to MEMFS, compare every output word against the
fixture and remove the result before the next test. All 19 probes pass
(seven CAT invocations, seven compare/cleanup probes, five fixture
checks). The initial profile filled the 4096-word /TEMP MEMFS by
retaining results; it is not acceptance evidence. The corrected test
passes and shuts down CLEAN.

All sizes below are decimal native 36-bit words.

| Build | TEXT | DATA | BSS | Peak logical VM |
| --- | ---: | ---: | ---: | ---: |
| Previous GCC CAT | 1563 | 1 | 45 | 3072 |
| GCC V1 | 1763 | 1 | 45 | 3072 |
| KCC V1 | 2325 | 1 | 45 | 4096 |

| Build / mode | Observed stack occupancy | User instruction samples |
| --- | ---: | ---: |
| Previous GCC, plain S6REC | 85 | 12387 |
| GCC, raw | 98 | 3567 |
| GCC, -6 | 106 | 14243 |
| GCC, -NE | 135 | 302973 |
| KCC, raw | 100 | 4684 |
| KCC, -6 | 110 | 18958 |
| KCC, -NE | 143 | 416789 |

Stack occupancy is the largest sampled SP minus (initial VM - 1025),
including startup arguments. It is an observed workload maximum, not a
formal stack bound. All seven runs retained their initial logical VM
and BRK floor, with zero observed heap growth and no invalid BRK/stack
diagnostics. The 1024-word stack reserve is unchanged. The configured
U-area is 328 words, separate from the user VM. The observer's peak sum
of owner-matching MM extents was 7496 words for the GCC images and 8520
for KCC; each contains another 4096 words beyond VM plus U-area. That
additional ownership/transition cost is not attributed to private CAT
storage by this measurement. Do not equate it with steady-state CAT RAM.

Raw GCC copying uses 71.2 percent fewer sampled user instructions than
the old S6REC-copy path for identical output words. Explicit -6 uses
15.0 percent more; it no longer performs a terminal query per record.
Instruction counts are a speed proxy, excluding kernel and device time,
not elapsed time or PDP-6 hardware timing. The new image costs 200 more
TEXT words but does not cross a GCC logical VM allocation boundary.
Formatted copying is substantially more expensive than raw copying;
its extra work is not required on the default path. No new optimization
or implementation change is made by this profile.

## Reproducibility

Tests: daimos-testkit/tests/host/cat-v20261212-1 and
tests/validation/cat-v20261212-1, including run-profile-v20261212-2.sh.
Observer: tests/validation/daimos-dsh-vm-observer-20261207-v28.py,
plain DXR binding V20261212-2.

Evidence roots under HOME/tmp:
daimos-cat-v20261212-1.xaHicu (images and functional evidence),
cat-profile-v20261212-2.MoAI70 (observer, signatures, profile logs),
cat-profile-media-v20261212-2.TR7amS (input and reference outputs),
edcore-dsh-live-v4-gcc-off.q6LVkU (accepted profile and CLEAN check).

GCC candidate SHA256:
65b174bee77cbafe8e642d8dbf5d38508f9a386a8b0e8f91f244d91f12dd1bb9.
KCC candidate SHA256:
f905b42087d4cb3483b684711373006f29c64c6d45ca3533182f52a1b855def5.
Previous GCC CAT SHA256:
e91c0a87321e80deb99afdac645d28098a7b2ea5b5d3723cdc75b61ba2ca9180.

Individual CAT functionality and bounded-resource review complete on
this fixture. No production installation or commit; integrated release
acceptance remains separate.
