# DSH packed alias pairs and shared assignments (V98)

Private V97-derived minimal candidate. Exact V94 executor control
object reproduced before replacement. C-only changes reuse existing
qualified native SIXBIT and record routines; no new handwritten ASM,
resource limits, kernel ABI, stack reserve or production integration.

## Representation

The existing eight stable alias pointer slots retain their layout.
Each occupied slot now reserves a fixed 14-word pair of consecutive
plain counted name/value records. NAME=VALUE admits at most 64 chars,
so nonempty name plus value is at most 63 chars. The sum of the two
rounded payload word counts is at most 12; the two headers make 14.
Allocation does not depend on the current split. Replacement writes
the pair in place without allocating, including when all slots are
occupied or the allocator refuses a new request. Preserve listing
order, absent-name UNALIAS success and full-table failure. Native
record equality reads only significant words of bounded plain input;
no full fixed structure member is accessed through a short record.
ALIAS listing uses the existing counted output primitive. Expansion
uses the stored value record directly and preserves the ALIAS command
exception, nonrecursive behavior, whitespace splitting, quote mask
movement and subsequent globbing. Bare assignment and SET/EXPORT
share the split-and-store path, preserving status and pipeline rules.

| Private minimal | V97 | V98 |
|---|---:|---:|
| Executor TEXT | 4972 | 4969 |
| Executor DATA/BSS | 7/7 | 7/7 |
| Resident image octal | 016755 | 016752 |
| Resident BSS octal | 003403 | 003403 |
| Parser window | 1578 | 1578 |
| Initial VM words | 10496 | 10493 |
| Alias reserved payload words | 24 | 14 |
| Eight alias extents incl. V97 live headers | 200 | 120 |

Initial -3, remaining253 to10240. Dynamic request -10 per alias;
-80 for eight exact extents, before any absorbed free-list residuals.
This is a reserved extent calculation and verified allocation request,
not a measured reduction in whole-shell peak or rounded VM pages.
Single assignment record, prefix comparison, split helper, shared slot
search and other pair trials were larger. Fixed combined capacity
avoids replacement failures introduced by exact-size reallocating pairs.

## Qualification

Actual old/new ALIAS/UNALIAS cases extracted into guarded allocation
fixture. GCC/KCC SIMH exhaustive 2016 name/value length partitions per
version, same-slot replacement with all new allocations denied, exact
listed text/length/CRLF, guard words, all eight slots, ninth rejection,
failed new allocation, reuse and complete release. First exhaustive
AAP reference attempt timed out (WALL_TIMEOUT); no semantic failure
established. Versioned v98b harness runs the same full matrix on SIMH
and 85 selected length partitions on AAP plus full-table/refusal cases.
All eight old/new GCC/KCC SIMH/AAP runs PASS. AAP whole-fixture counts
GCC679640->685654 (+0.885%), KCC962474->970718 (+0.857%). Includes
fixture guard traversal (more guard words for the smaller extent),
not pure alias execution or whole-shell speed. Accepted small measured
fixture cost for dynamic reduction; matched full-shell timing open.

Full170/170 each on V91 GCC/KCC kernels, 340/340 total including
10 new alias probes, 11 retained V69 probes and 149 V93 suite probes.
CLEAN and orderly HALT, observed PS12288 words (not a high-water bound).
Both complete overlay pairs validated; all four hashes reproduced.
No production install/commit. Compact integration, standard/tape,
pressure/high-water and native KCC compact shell remain open.

Normal DXR 07711d9c567071cef4dbb1d6369cd11f7f6b7535f05b1288e5aa7017ae630091
Normal bundle c1771d29f654a3d776d2a784948f9e64c4c892085e72203e3bead0b2968af718
STRIP DXR 8b3f2079fae4129d0a708632789f1c762b496042515a1d9cc91a2b73cda851b3
STRIP bundle d93eafceff9968e60e4e96b638e3d463fbba021fae041257b4ceff050962be74

Testkit probes/daimos-dsh-alias-20261208-v98.txt,
tests/experiments/daimos-dsh-executor-20261208-v98.c,
daimos-dsh-alias-link-20261208-v98.py,
daimos-dsh-alias-bound-20261208-v98.c/.sh and v98b.c/.sh,
dsh-v98-replay-20261208. Evidence HOME/tmp/dsh-alias-v98.hWq1D2,
dsh-alias-link-v98.z_sd81ua,dlink-strip-dsh-v76.07cyuk0l,
dsh-alias-bound-v98.atCyDd (initial timeout),
dsh-alias-bound-v98b.i3bASG,dsh-v98-replay._gwkw1_s,
dlink-strip-dsh-v76._81f1vyt,edcore-dsh-live-v4-gcc-off.9lfTHT,
kcc-off.wxIb1k. Regular DSH struct and source unchanged; integrate
opaque pair representation with proper types in production.

## V200 production integration (2026-12-09)

Packed alias pairs are integrated into the regular DSH source. See
DSH.MD V200 for actual production sizes and native qualification.
The earlier private-candidate sizes remain historical.
