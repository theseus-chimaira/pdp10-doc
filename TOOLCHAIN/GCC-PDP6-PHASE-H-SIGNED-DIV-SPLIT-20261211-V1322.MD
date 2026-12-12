# PDP-6 GCC Phase H: signed DIV sharing with preallocation split V1322

2026-12-11. V1310 keeps the original dividend visible in the
signed SI DIV/MOD parallel and lets CSE share both results, but
matching reload changes the bitfield register allocation. V1317
uses the existing preallocation split pass to restore the explicit
dividend-to-pair-lowpart copy, followed by the established
pdp10_sdivmodsi4_166 pattern. V1318 requires a register pair,
nonoverlapping divisor and distinct dividend lowpart. The split
creates no new pseudos, retains matching constraints and the
Type166 widened DIV and +1 special case. V1317 assembly-only;
six focused assemblies match V1318. V1315 not implemented.

H1024:308 exact/704 reused/12 fresh PASS,-12 summed resident
words,-55920 model ticks,unchanged stack,no absolute regression.
All twelve changed objects are bitfield-cast-promotion-v1. The
four V1310 O2 losses disappear. G462:276 byte-identical objects,
186 identical assembler texts without a new object; eight
comment-only changed texts among the identical objects. Inherited
G462 qualification, not an additional whole-program replay.
V1321 reuses V55 inputs and V142b guest runner:64 model runs,
62 signed input pairs per run PASS. All12 optimized V1318 qr
profiles contain one DIV instead of two; O0 retains two.
O1 qr 24->11,qr5 18->8 instructions. Not exhaustive arbitrary
RTL overlap or hardware timing; general DIV allocation open.
KCC shorter28/814,Os22/256,O2 152/256. Total -20531 summed
resident words vs V1038. Private candidate, production unchanged.

Manifest PDP6-GCC-PHASE-H-SIGNED-DIV-SPLIT-20261211-V1322.json
SHA256 fcdffe78adbf38278f86fb2a774ed81801232eecc063a4d236b136b19136e8c5.
