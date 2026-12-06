# DAS V12 nonrecursive native expression parser

2026-12-06. Qualified isolated candidate, not standard build.
V10/V11 overflowed the user stack at eight nested parentheses;
V12 replaces recursive unary/group/binary descent with a bounded
expression-sized pending stack. One word per open group, two
words per pending binary operation. Binary descriptors retain
all existing relocation fields and precedence; unary chains
compose an affine transform on the 36-bit value and preserve
the relocation restrictions. Pending capacity is bounded by
input length and maximum open-group/precedence nesting.
The old host parser and source limits remain unchanged.

KCC dynamic-frame aggregate result ABI bug discovered during the
initial experiment; corrected compiler source adopted separately.
See KCC-VLA-AGGREGATE-RETURN-20261206-V1.MD. The exact private
corrected KCC is required. No source workaround or global KCC
prefix replacement.

Final isolated candidate-v5 splits variable allocation from a
fixed-frame evaluator. It compares native packed scratch names
before unpacking, avoids a second symbol temporary, uses native
9-bit byte lanes for ASCII7 scratch packing/unpacking (same
record format), and directly evaluates immutable expression
text. Optional outer bracket boundaries are validated without
a 256-character local copy.

Image 2483 + BSS 11254 (including 10528 overlay window) +
1024 stack + origin 16 = 14777 logical words. Rounded VM
15360, U-area 328, direct owned peak 15688. Layout 10151,
prepare 1799, emit 10512, finish 8693, cold 10133, setup 1134.
Protected layout tail 272; DOVL02 42450 words. Net logical
+160 vs V11; no rounded RAM increase.

SIMH/D6FS, clean DAIMOS with prior packaging. Kernel maps
byte-identical to reference. Final observed results:
18/18 deep expression, 2/2 mixed arithmetic (86 independent
reference values), 21/21 installed regression, 63/63 stress.
46 observed exits, all direct peak 15688 and bad=0.
Maximum stack: deep 568, mixed 573, regression FORWARD 718,
stress 570. Parallel jobs, combined nesting, cleanup pass.
Old recursive failure retained as evidence. No universal stack
bound or reduced EXEC stack reservation claimed. No TSFS/DTFS,
KCORE change, shared-prefix installation or Git commit.

The standard V11 build remains pending coordinated availability
of the corrected KCC. The V12 review patch is staged in the
evidence directory. This is a qualified candidate, not an
installed release.

Evidence: /home/theseus/tmp/das-stack-20261206-v1.tuIWyp
candidate-v5, build-v10, review-v12-v1/v12.patch,
direct-{expr,mixed,regression,stress}-v12/guest-v1/run/{results.tsv,simh.log},
kcc-aggregate-v1/new/kcc. Testkit:
tests/validation/das-stack-20261206-v1.

SHA256:
candidate-v5/das.c: 5e512bef922b2f6f4c16301d126a54068d8015ef04564af9347c6c9e3dbd6ee1
candidate-v5/Makefile: 8ea3fb6bc15fed2e53a37e23868289ae690e86ffafd0b71e1f2dc3ecee7138c7
build-v10/das.dxr: e79650a5d162a1bda6d1d1f72ae245dbb1fde53c2bbaa15cbc082d59e9c700a8
build-v10/DOVL02: f959157b71a44c7e45145fa1ee31f24591f9b8cbc084002b40b58e8ff2636af1
kcc-aggregate-v1/new/kcc: f0e9f205a6718cb41b9765d9d7f73bc3130d3d2407156078fffd7f785539c459
