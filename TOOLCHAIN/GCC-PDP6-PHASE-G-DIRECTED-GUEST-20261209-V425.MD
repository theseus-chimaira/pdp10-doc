# PDP-6 GCC directed lowering guest qualification and divisor repair v425

2026-12-09. Continue from v408. System v382 unchanged; private clean
candidate v417. No KA10 work and no new full testkit sweep.

## Independent build

v409 reconstructs the complete v403 source from archived HEAD and
source-v408.patch and performs a canonical clean build. All generated
insn files match v400 and all 44 non-host installation files match
v389. Four host executables differ, including cc1; no host-binary
identity claim between separate build paths.

v409 cc1 SHA256
57d449aaee8695d907fb7422f8569a9ea6c3f18cfd4106a2d478354d6c2af417.

## Actual directed guest execution

v410 attempted to print actual matcher input/output patterns with
default instruction lengths. The maximum length of move_and_skipsi
is not the actual chosen alternative's length, causing its output
routine to try printing an unallocated scratch. v411 uses ordinary
branch shortening but lacks the normal entry note before the first
branch, causing a test-harness segmentation fault. v412 supplies the
entry note, isolates instruction chains, disables only CFG-derived
alignment heuristics for the synthetic window, invokes the actual
shortening pass and printer, and checks that the original probe
function's assembly is unchanged. No production compiler changes
were made for these two harness failures.

v413 runs the actual pre-/post-match printer fragments for all 13
peepholes on AAP and SIMH. Test initialization, checks and fallthrough
sentinels are independent assembly; only local label names of the
fragments are changed. Six initial word values per pattern/profile/
side, including zero, one, all ones and signed boundaries. Dead ACs
and QI scalar padding are intentionally outside the comparison.
v414 obtains the actual 503 split result with assigned hard registers
and prints its LDB using the backend. v415 runs it alongside an
independent reference extraction; second and fifth words have
different low nine bits, distinguishing the former +4 defect.
648 reference/replacement cases per model, eight images, 16 runs.
The 503 reference is independent assembly, not an unsplittable
pre-reload instruction. The directed tests cover selected contexts,
not all alias, address, liveness or branch-distance variants.

## Combined unsigned word division defect

v416 test-only dispatch selects expand_twoval_binop with the registered
unsigned optab in ordinary C; normal optimization, reload and output
remain in use. The normal control and test compiler with dispatch
disabled emit identical assembly. All 32 ordinary model runs pass,
but forced combined lowering fails in 12 optimized profiles on both
models (24 wrong results; eight O0 runs pass). Each of the 16
profiles invokes generator 534 eight times. The high-bit constant
divisor 0400000000001 is misclassified as positive when CONST_INT is
zero-extended to the host, producing signed DIV on a negative target
word. The separately compiled ordinary constant path had optimized
that divisor without calling this generator.

v417 fixes the shared condition for udivmodsi4, udivsi3 and umodsi3
through pdp10_positive_word_divisor_p: interpret the low 36 bits and
permit hardware signed DIV only for a constant in [2, 2^35-1].
One remains handled separately; arbitrary nonconstant divisors
use the general sequence. The positive instruction's recognizer
enforces the same condition. Retire its old register/memory
alternative because no production producer supplies an explicit
range proof. Its two remaining immediate/literal alternatives
are renumbered 0/1; code numbers are unchanged. Historical direct
positive-register/memory tests are no longer applicable to this
pattern; future acceptance must explicitly reclassify that alt,
not silently retain its previous count. No loss of general variable
division functionality.

The v418 test logged literal backslash-n separators, preventing its
parser from accepting the otherwise successful guard checks. v419
corrects the harness and passes all 16 profiles, 64 model runs
(normal/forced on both models), with 110 independently computed
unsigned numerator/divisor pairs per run. All 128 observed 534
returns are nonnull. 160 direct recognition controls: 64 legal
immediate/literal cases with correct alternatives, 96 rejected
zero/one/high-bit (both host representations)/register/memory cases.
Division by one may fold before the optab; variable divisor one
is covered in the actual guest matrix.

## Final candidate rebind

v417 canonical clean build succeeds. All 44 non-host installation
files match v389. Five generated files change (recog, extract,
output, flags, emit); insn code header is unchanged. v420 exact
relink of the complete clean compiler before observer insertion.
All 1386 frozen TUs compile; 1370 assemblies exact and 16 changed
presentations with identical target objects relative to v403.
Observer/plain 1374 exact, 12 debug-only object-identical. All 88
natural generator observations retained, 963893 events.

v421/v424 rerun expanded 64 and original 48 ABI cells with the exact
v417 observer, plain/observer assembly equality and 224 model
passes. v422 rebinds actual directed matcher, splitter, optab and
DFSC controls to v417. v423 reruns the 648 directed cases per
model, 16 model runs. All 15 applicable residual roots now have
bounded directed execution (14 via printer fragments, 534 through
ordinary compilation with test-only optab selection). Union of
88 natural corpus codes, 577, and 16 residual codes (597 overlaps)
is 104, of which 103 apply to the PDP-6. DFSC remains KI10-only,
compile positive and rejected on PDP-6. Total 304 fresh v417
model runs (224 ABI + 64 division + 16 directed). Not a proof of
every operand combination or all 508 acceptance obligations.

## Changed VLA image cost

v425 verifies historical image/map/log identities and exact object
binding to v406 and v420. Actual linked images (TEXT/DATA/BSS) and
AAP step counts, relative to v361 historical linked VLA images:

* Four native71 cells: -8 resident words, +8 steps each.
* Four raw72 cells: +1 resident word, +1 step each.
* Sum over eight cells: -28 resident words, +36 AAP steps.

Correct stack representation has priority over the raw72 one-word
increase. AAP step counts are not physical execution times.
This is a bounded linked-image comparison; no claim that all
instruction-level cost/context joins or alternative pricing are
complete. In particular old code 187 alternative evidence must
be rebound, and native71 host-width coefficient review remains.

## Source and artifacts

v417 cc1 SHA256
10e98a81038651c8564a768a3d7080d9f6ed599df7b5543192dada172f589720.
Git patch HOME/tmp/gcc-phase-g-divisor-v417.G89xLZfy/source-v425.patch
SHA256 f0c6ea0a003c89ed6d28c0ea6d9e6189bf315086500ba98ce4b160db641a1093.
Applies cleanly to archived 550d35f5 and reconstructs all seven
tested source files byte-for-byte.

Manifest PDP6-GCC-PHASE-G-DIRECTED-GUEST-20261209-V425.json
SHA256 97dd910b057a365fb7540a6ee6191b85b0567a3ffbd99c928ea755ba6a88e86a.
Evidence HOME/tmp/gcc-phase-g-divisor-v417.G89xLZfy.
1450 testkit scripts, zero ownership issues. No source commit,
system installation or G6/G7 acceptance yet.
