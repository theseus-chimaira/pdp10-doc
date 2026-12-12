# DSH native SIXBIT library experiments V297

Scope: V287 GCC minimal PDP-6, KCORE excluded. RAM-first; the target
remains <=12288 peak logical VM words. V296 assembler corpus retained.

The V297 function census reassembles the C-generated input objects
byte-identically with DAS and records214 function spans/10124 words.
Spans may include literal pools; not exact dynamic instruction cost.
The census replays byte-identically. Function statistics, ten candidate
records and measured link results are in daimos-tools/research/p10super-v297/.

## Selected experiments

A001: reusable s6_getopt_v1 scanner plus internal character reader.
C195 TEXT -> native161. Preserve full unsigned36-bit index comparisons,
first-match semantics, complete descriptor validation before scanning,
borrowed argument views, return codes and native71 callee saves. The C
reference is unchanged. Existing V127 fixture23 cases passes with C and
ASM on both SIMH and AAP. The getopt-only linked DSH passes65 live state
probes; PS samples13312, not peak. No new equivalence verifier.

A002: packed SIXBIT truncation, u_s6_truncate_v297, takes a writable
count-prefixed record, bounded character count and payload capacity.
IDIVI and BLT retain the prefix, zero the unused tail and do not touch
adjacent words. Original fixed DSH C leaf retained for other profiles;
portable generic C reference also supplied. Signed C experiment raises
executor TEXT6614->6621 and is rejected. Native call replaces the old
leaf: executor6578 plus24 helper words, net12 saved. Testkit boundary
fixture408 cases for capacities0..11 and every valid length passes with
C/ASM on SIMH/AAP and C on host. Existing V233 finite VFS/alias/glob
fixture passes on both models. Initial fixture lacked u_s6_find link
input; adding the existing library fixes it. AAP needs deposit/step,
not the initial SIMH go/start arguments. No guest failure in these runs.

| Image | Words | BSS | Initial VM | Gain |
| --- | ---: | ---: | ---: | ---: |
| V287 exact |11273|998|13311|0|
| GETOPTS |11239|998|13277|34|
| Truncation |11261|998|13299|12|
| Combined |11227|998|13265|46|

The first integrated build chose the C reference because C and ASM
shared a basename. Separate versioned native filenames fix rule
selection; the normal private GCC minimal build reproduces the
independent combined link byte-identically. Image SHA256:
da9d8dc442822e8b5a7ec755fb30721365366a5775eb4106d7f05f589ec8757c.
Private branch experiment/dsh-v297-native-libc-20261210-v1,1ec68c42.
Testkit1cf95a6: daimos-s6-native-20261210-v297.sh and truncation fixture.
Evidence HOME/tmp/p10super-dsh-functions-20261210-v297.8jJkX0 and
HOME/tmp/s6-native-v297.om3Cwg. No production merge/install, compiler,
assembler or kernel change. Combined pressure/native release matrix
not run; last measured pressure peak V28714336. No claim of page gain.

Next examine shared packed-text reader103 words and wildcard matcher72;
heap235 words requires preservation of coalescence and BRK ownership;
large executor/expansion/IR routines first isolate reusable leaves and
preserve all admission checks. No unmeasured savings counted.
