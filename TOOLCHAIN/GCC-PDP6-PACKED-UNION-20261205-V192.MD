# GCC PDP-6 packed union root qualification (G5a3d5i, v192)

## Scope and results

Qualify the word-addressed union root acceptance introduced in
v191a without changing compiler sources or binaries. Two new
fixtures use only the active record union member.
gcc-pdp6-packed-union-root-v192.c exercises indirect and volatile
by-value union roots, dynamic member arrays, a postincremented
index, neighboring fields and preservation of the caller's copy.
gcc-pdp6-packed-union-width-v192.c exercises 9/18/27-bit leading
fields with a crossing 36-bit scalar, a three-word union,
and a one-word union with signed nine-bit field. Both volatile
and nonvolatile one-word parameter forms are exercised.

32 new exact independently reconstructed image/map links,
64 AAP/SIMH executions PASS. Both architectures and integer
ABIs, O0/O1/O2/Os. Normal and GDB-traced assembly identical.
700 post-reload field-emitter calls, no nested/derived
reconstruction, late split or AC0-source store. Twenty exact
O2 function output checks: three crossing field stores and
two one-word parameter stores across four profiles.
The crossing 27/9 and 9/27 fragments use DPB; the two 18-bit
fragments use HRRM/HRLM. Nonvolatile one-word union updates
use AC1 directly, while the volatile parameter has a stack
memory home. These are actual emitted paths, not assumptions
about all union argument layouts.

Two retained-evidence audits reproduce the semantic manifest.
The v191a source, compiler, host tools and archive identities
are verified unchanged. Retain the previous 428 candidate links
and 856 guest executions without rerunning them. The 32 new
cells are distinct from the inherited cells. The combined
bounded domain is 460 links and 920 guest executions, not a
fresh 460-cell matrix. No runtime rebuild or new MD inventory
is necessary for this unchanged-compiler checkpoint.
No new defect established; no source implementation change.

## Remaining scope

Other union layouts are not formally verified. The original
synthetic AC0 collision remains unresolved globally. Natural
nested split-store interference, derived-address reachability,
remaining metadata/fallback, general alias/interference, pair
operands, exceptional RTL and G2/G5-G7 remain open.
No full cross-CPU sweep, measured RAM/speed claim, production
installation or commit. DAS size deferred.
source_complete=false, deployment_ready=false.

Private candidate: HOME/tmp/gcc-task-g5-indirect-root-v191.xJho5gAd/prefix-v191a.
Evidence: HOME/tmp/gcc-task-g5-union-root-v192.wxtrpVHL.
Final manifest: PDP6-GCC-PACKED-UNION-FINAL-20261205-V192.json.
SHA256: fefc246890c827003c14b0ea4cc59ba773730ef286ed3ca709550d8babcf86f5.
