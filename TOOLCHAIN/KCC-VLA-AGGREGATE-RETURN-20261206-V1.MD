# KCC dynamic-frame aggregate-result ABI correction

2026-12-06. Discovered during DAS V12 nonrecursive expression
evaluation. The VLA allocation moves AC17; AC14 anchors the
fixed frame. autooff_v11 already computed an AC14-relative
displacement, but gcall used code13 (AC17-relative immediate
address) for the aggregate result slot. The 3/4-word register
result stores also used AC17. greturn fetched the hidden
large-result pointer relative to AC17 instead of the fixed
argument frame. This could overwrite unrelated stack words,
produce invalid returned structures or return to an illegal
instruction. No DAS source workaround.

ccgen2.c now uses retstructaddr_v1 for all aggregate call result
addresses, and frameindex_v11 for register-result stores.
ccgen1.c uses the fixed frame's first hidden argument slot
(-1 - fnframesave - maxauto, AC14) for large aggregate return
in a dynamic frame. Existing non-VLA paths are unchanged.

Old source 1c01dc1d6d2e46be6e4a7e7b35f12835574c5ef7,
old built compiler emitted identical first reproduction assembly
to the installed compiler (SHA256 40b45efa3df376f79cdd03e169d6aea8ee72387c64aec599bc0d5870092da328).
Private corrected host compiler SHA256
f0e9f205a6718cb41b9765d9d7f73bc3130d3d2407156078fffd7f785539c459.

Independent SIMH/D6FS test: five-word result across dynamic
caller/callee, three-word and four-word register results, and
five-word result with extra stack-passed arguments. VLA sentinels
verified. Both -O and -n. Old first three modes exit 1, old
stack-argument mode exits 131073. All eight corrected runs exit 0.
Initial two-mode reproduction old FAIL/FAIL, new PASS/PASS.
DAS V12 fixed-compiler initial build also passes all 18 deep
expression probes (up to 100 parentheses, 200 unary minus)
and all 21 installed regression probes. The old compiler build
failed those DAS probes with illegal UUO or secondary scratch
errors. Kernel maps must match for memory observations.

Scope: corrected source adopted into main KCC checkout at pinned
base, verified byte-identical to isolated source. Shared installed
compiler unchanged; coordinate installation with other work.
No full ABI matrix, native KGEN execution/self-host qualification,
KCORE changes, TSFS/DTFS tests or Git commits.

Evidence: /home/theseus/tmp/das-stack-20261206-v1.tuIWyp
kcc-aggregate-v1/fix-v1.patch, old/new-build.log,
guest-v1-run/guest-v1/run/{results.tsv,simh.log};
kcc-aggregate-v2/guest-v1-run/guest-v1/run/{results.tsv,simh.log};
expression-v12b and regression-v12b logs.
Testkit: tests/validation/kcc-vla-aggregate-20261206-v1.

## Host compiler release (2026-12-06)

User approved commit, push and installation with DAS V14.
Rebuilt main host compiler matches the qualified corrected
binary exactly. Native KGEN/bootstrap and shared runtime
libraries remain unchanged; broader ABI qualification is open.
