# GCC PDP-6 native halfword stores v314

Continue the original v300 dynamic coverage queue on unchanged
private v301. Codes 53 (*HLLM), 56 (*HxRM) and 57 (*HxLM):
four base/PDP-6 native71/raw72 profiles, 56 direct RTL rows per
profile, all 224 recognized and printed. Zero length deviations.
Check source ACs, all other ACs, SP, destination and neighboring
memory word using independent native halfword oracles.

For codes 56/57 distinguish a direct left halfword address,
a native 18-bit right-half pointer (P=0,S=18) without MEM_OFFSET,
and the same right-half pointer with explicit MEM_OFFSET=2.
The initial probe incorrectly encoded the left-half P field
for right-half cases; correct that input and rerun. The corrected
probe yields 80 successful positive guest groups and six intended
negative groups (172 successful model outcomes, 2560 positive
vector/model checks). All left-half cases and explicit-offset
right-half cases agree with the oracle.

32 right-half groups without MEM_OFFSET fail on both AAP and
SIMH, at vector 2. Printers select HRLM/HLLM instead of
HRRM/HLRM. The output_bitfield_move selector falls back to
pdp10_pointer_offset(address) modulo UNITS_PER_WORD, which
does not identify the encoded right-half selector. This is a
reproduced direct RTL mismatch; natural producer reachability
and the exact valid metadata domain remain to be established
before classifying the complete defect and implementing a fix.
Failure sources, objects, images, maps and both logs hash-bound
in failures-v314.json. Do not repair during the coverage run.

Code 53 gains bounded evidence; codes 56/57 retain open failed
contexts. No general allocation, memory metadata, timing or
ordered request closure. Delete 1387 obsolete first-attempt
files; retain only corrected run and required dependencies.
One manual test registered; 36 pre-existing ownership issues.

Manifest PDP6-GCC-HALFWORD-STORES-20261208-V314.json.
SHA256 c640f0896f550470ed96d93679a418b81d5bcbb83df4892c8dea509434ee078a.
No compiler change, install, commit or KA10 integration.
