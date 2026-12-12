# PDP-6 GCC Phase G private pointer-size experiment v353

2026-12-08. Extend v352 by choosing the dynamic word sum as the
result and restoring the original pointer's full left half. A separate
sum pseudo preserves the source when it overlaps the requested result.
Commutative ADD allocation may reuse a dead displacement AC. Preserve
18-bit wrapping, selector and I/X bits; do not remove the correction.
Relink the private compiler against retained v322 build objects.

Per ABI corrected v322 -> v353 TEXT words: heap 301 -> 295;
stdio v1 962 -> 944; v2 996 -> 978; v3 1972 -> 1916. Total 196
words saved across eight archives, 36 more than v352. DATA/BSS
unchanged. All 116856 candidate synthetic checks and ten expected old
mismatches, 72 C cells/144 model runs, 102 optional caller pairs/408
model runs pass. Aggregate resident words decrease by 3212 and AAP
steps by 316186 relative to corrected v322. 90 images shrink and 90
have fewer steps; no individual word or step regression versus either
v322 or v352. Aggregate figures are not one application's footprint
or elapsed execution time. All 2180 output artifact hashes verified.

Both local test processes exited. Prefer v353 for clean rebuild and
broader qualification. No source merge, live installation change,
new classification or full Phase G acceptance. Older installed
archives remain smaller; 482 aggregate TEXT words of the original
size regression remain. No target defect observed.

Manifest PDP6-GCC-PHASE-G-POINTER-SIZE-20261208-V353.json.
SHA256 8f4f0f01a912c1a85eb70ee0d18b2cf42e345f209ca0c76c5625d1d4063cd35d.
Evidence HOME/tmp/gcc-phase-g-pointer-size-v353.1cg6Bb9V.
