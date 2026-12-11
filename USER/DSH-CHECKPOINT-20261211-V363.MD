# DSH V360 / V363 source-integrated development checkpoint

2026-12-11. The selected baseline is the heap-only V360, not the
larger V359 arena variant. This is a functional development checkpoint,
not acceptance of the final memory-size goal or release 0.9.

| Metric | Words |
| --- | ---: |
| DXR image | 10313 |
| TEXT | 9242 |
| DATA | 1071 |
| BSS | 933 |
| Initial logical extent before page rounding | 12286 |
| Initial rounded VM | 12288 |
| Depth BRK peak | 12398 |
| Depth VM peak | 13312 |
| Depth SP peak | 11987 |
| Regular swap BRK peak | 12340 |
| Regular swap VM peak | 13312 |
| Regular swap SP peak | 11811 |

DXR SHA256 c04085d69ab9da90dcd934c6913ac5b0e01726a0c9e0d6b4576d520fcac964d1.
KCORE SHA256 54bb5532287630b5010ce4220d93c29cd0689882abab7e9bdcffea4a44250e9f.
GCC minimal-000 fresh source build, original V300/V301 frame passes and
V313/V314 startup layout, exact V360 image reproduced. The shared
u_text_close implementation is retained for MOUNTALL and other users.
V345-V350 scheduler publication corrections, V319 DCS completion latches,
V352 CTY PIA clear. No new compiler or folding optimization.

PDP-6 SIMH 96K: profile56/56, depth12/12, regular swap11/11, three
concurrent CTY/DCS/GE rounds pass. All completed guest filesystem checks
CLEAN. Valid depth and swap observer runs show zero heap, BRK or stack
invalid diagnostics. Direct swap witness reports two pressure children,
DSH SWAPPED PID3 and SWAPRC0. One initial multitty attempt had a missing
PTR path in the copied fixture; excluded, repeated on correct media.
The 110-word peak BRK deficit and 1024-word rounded VM deficit remain.
Standard101 and standard111 gates are unresolved (not qualified here).
V361 sized allocations were not built or selected. Stack and argument
limits and kernel OOM policy are unchanged.

Checkpoint branch in each repository: checkpoint/dsh-v360-20261211-v363.
DAIMOS fcbaf3e33b9f1d952a84c2c82c8baf23625de61d;
sims 65e27fdb5b8e1d0d3bc6bd795e0361f6f41b3ef8;
daimos-testkit 402102c57e36d226f44ef1d6d348a270d452cdeb.
Existing unrelated local main-branch changes are not included.
