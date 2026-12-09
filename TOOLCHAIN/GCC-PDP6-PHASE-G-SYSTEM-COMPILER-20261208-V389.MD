# PDP-6 GCC v382 system compiler and current runtime v389

2026-12-08. User approved intermediate production promotion of the
exact v382 binary. Compiler SHA256
493a3f0bdc3204467e1d594b302378c05093097e729749a7f9d3e57e5c95e468.
Source commit 550d35f5 consolidates the exact v361 pointer optimization
and v382 three-source native71 arithmetic repair. Replace cc1
atomically under PDP10_PREFIX, preserve permissions and old bytes,
verify the six actual architecture/ABI driver selectors. All 48
signed/unsigned/residual configurations replay through the installed
driver without private -B: 96 model runs, 66144 positive word checks,
48 exact v382 assembly/object/image/map pairs.

The canonical runtime rebuild reproduces all 14 v361 archive hashes.
Install eight native71/raw72 GCC heap/stdio archives and listings;
install the shared native heap in the KCC view, as specified by
install-core-v3.sh. Preserve KCC-specific formatters, DAIMOS OS libc
and unrelated installed tools. Compared with corrected v322, eight
GCC archives save 196 TEXT words, DATA/BSS unchanged. They remain
482 words larger than historical installed archives; the historical
smaller code does not establish correct pointer-wrap behavior.

All 220 libgcc member recipes rebuilt using actual installed GCC and
verified generated headers. All four architecture/ABI archives
exactly match the installation. Recompile 102 optional callers and
independently reconstruct selected archive members and linked images.
98 exact v353 image/maps retain 196 prior model outcomes; four
changed console images pass both models. Initial replay completed
execution but failed report serialization on a str/Path mismatch.
The corrected existing-artifact audit verifies all 102 results and
does not rerun guests. Shared KCC allocator opt/noopt PDP-6 AAP/SIMH
4/4 PASS; archive extraction and missing-provider negative PASS.
1426 registered testkit scripts, zero ownership issues.

Manifest: PDP6-GCC-PHASE-G-SYSTEM-COMPILER-20261208-V389.json.
SHA256 a68d800885255d7333e58a525cb3fcc96b991fa394c9ce9ef6a8ac37c009db49.
Evidence: HOME/tmp/gcc-pdp6-system-v385.upxbrilb (old cc1 and runtime
backups, install-v385.json, runtime-v386.json, signed/unsigned.json,
libgcc-v387.json, optional-v387.json, kcc-heap-v388.log).
This is a qualified intermediate installation, not G6/G7 closure.
The independent clean build and full affected compiler-context
evidence rebind remain outside this completed promotion.
