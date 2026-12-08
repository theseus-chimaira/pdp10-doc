# PDP-10 stdio source consolidation v329

2026-12-08. Common source KCC 72fd96a, GCC 6a0dc378, testkit
83d0bf1e. All published. No installed archive or compiler changes.

The four libgcc archives are static CPU/ABI combinations: base
and PDP-6 native arithmetic, each native71 and raw72. The two
integer ABIs remain separate. A native71 private conversion
member in common libp10c-v2 is excluded from raw72.
GCC and KCC share common memory/string/conversion and allocator
sources; math and stdio may require compiler-specific binary
implementations. The installed heap native GCC and KCC members
have exactly identical text, data, BSS, symbols and relocations;
only integer ABI metadata differs (71 vs untagged). Do not retag
objects or infer raw72 suitability from untagged metadata.

The old GCC-only buffer formatter and shared v2 formatter had
duplicate implementation. Preserve the three existing link
profiles, but remove GCC's 328-line p10stdio-format-v1.c.
The canonical KCC runtime/libc/p10stdio-format-v2.c now supports
P10STDIO_BUFFER_ONLY_V329: exclude callback fields and entry
point, preserve compact buffer overflow handling and internal
symbol names. The callback and floating profiles are unchanged.
The native and raw72 GCC build recipes both select this source.
v3 already includes the common implementation with float support.
All three profile names remain valid, with no silent ABI change.

Fresh real archive builds with installed GCC v322 reproduce all
six historical-source archives byte-for-byte, across both integer
ABIs. Historical sources recovered directly from Git commits
e18fc827 (GCC) and e10e46f (KCC). Both KCC v2/v3 objects also match
the historical-source rebuild exactly. New testkit regression links
the new archives with the actual driver-selected libgcc and
installed libc, independently reconstructs images/maps, and
executes 36 base/PDP6, native71/raw72, O0/O2/Os, v1/v2/v3 integer
buffer fixtures (v3 also checks %f). 72 AAP/SIMH runs PASS.
Ownership 1349 scripts, zero issues.

Installed versus freshly rebuilt formatter TEXT words, same for
each integer ABI:
  v1: 894 -> 962
  v2: 928 -> 996
  v3: 1786 -> 1972
The increase is present even when compiling the old source with
the new compiler; consolidation adds zero words. These are member
sizes, not peak stack or complete image size. Keep the smaller
installed archives until runtime size/quality reconciliation.
Compiler/private va_list distinctions remain. A future unified
link interface should separate optional floating support from
integer-only code; ordinary static archive selection cannot infer
the runtime format string, so explicit float-profile selection
remains necessary unless a different verified mechanism is used.
Do not collapse distinct ABI/profile contracts just to reduce
archive count. No full runtime/Phase G rebind, no KA10 work.

Manifest: pdp10-testkit/manifests/
PDP10-STDIO-SOURCE-CONSOLIDATION-20261208-V329.json
SHA256 b7bc28d58038107ab6f2802a9ab1e3ebd63d9c2c570c55c70a95b40c1d689931.
Evidence: HOME/tmp/pdp10-libc-consolidation-v329.5IBUQnYg.
