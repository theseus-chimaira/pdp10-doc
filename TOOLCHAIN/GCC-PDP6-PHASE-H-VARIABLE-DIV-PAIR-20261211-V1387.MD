# PDP-6 GCC Phase H: variable unsigned DIV pair V1387

2026-12-11. V1378 retains the V1362 read/write DI result-pair
pattern and its guarded preallocation split. Restrict V1330's
complete simultaneous word-definition recognition to UDIV/UMOD
with identical operands and a register divisor. Explicit old
source dependencies remain scanned. Other complete word pairs,
including constant division, retain original flow analysis;
generic accounting and allocation optimization remain open.

H1024:304 exact/704 reused/16 fresh PASS,-476 summed resident
words,-2401668 ticks,-128 summed stack words,zero absolute
losses vs V1318. Only bitfield-cast-promotion-v1 changes.
G462:300 exact assembly/122 changed text object-identical/40
changed objects,40 paired programs PASS,-316 words/-2339806
ticks/-8 stack. All32 H and4 movement losses of V1369 absent.
V1381 64 guest runs,110 input pairs/run PASS.

One natural G462 timing loss remains: residual-72-base-O2,
-5 words,+1803 ticks,0 stack. V1384 controlled replay adds five
unreachable diagnostic-only words after divmod, restores original
map and gives22696831 ticks vs22701927 baseline and22703730
natural candidate. Candidate and padded opcode counts, steps,
and memory-request counters identical. V1386 extracts exact
emitted divmod bodies, actual input19/7, return205; fixed
entry/caller placement, repeat counts1,33,65, both models pass.
Repeat slopes show one fewer instruction and5096 fewer model
ticks per call-plus-control. Placement difference6899 ticks;
classify the one natural loss under V1236. No production padding,
no blanket timing tolerance. V1385 last increment assertion
mistakenly64, corrected to32 in V1386.

KCC shorter28/814,Os18/256,O2 156/256. O2 relative rank worsens
by4 without absolute losses; Os improves by4. Total -21007
summed words vs V1038. Private candidate, not installed. Cost
model requalification, generic flow/constant DIV, valid-domain
and release gates remain open. No broader architecture or
physical timing claim.

Manifest PDP6-GCC-PHASE-H-VARIABLE-DIV-PAIR-20261211-V1387.json
SHA256 1b942e8fba0419f61c06515c305b4b4ed67e56fb07620309918c732289fda220.
