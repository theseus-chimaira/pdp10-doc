# KCC v65o: consolidate wide comparison generation

KCC a4641f0; PDP10-testkit 0af5a3d2; parent e08e4cf.
Signed and unsigned relational comparisons now share one generator.
Independent label counters, register-resident fast path and spill
ordering are preserved. The older fallback was unreachable for the
four relational operations accepted by both former helpers. Equality
and inequality share generation, retaining the conditional TRNA.
KIR7 and KPCODED v25 are unchanged.

Of 288 differential compilations (PDP-6/KI10, optimized/unoptimized),
280 produce byte-identical assembly and eight retain existing
rejections. All 564 wide semantic cells match the parent (466 pass,
98 compile_only); 82 phase checks pass. The 392 policy guard cells
retain identical keys/statuses (132 pass, 260 policy_fail). No original
failure cohort was reclassified. Testkit records source and differential
manifests for the repeatable checks.

Native static footprint (decimal 36-bit words):

| Phase | Image | BSS | Total | Delta v65n |
| --- | ---: | ---: | ---: | ---: |
| KCC/KCPP | 31820 | 3464 | 35284 | 0 |
| KPARSE | 58223 | 3301 | 61524 | 0 |
| KGEN | 59603 | 1400 | 61003 | -568 |
| KOPT | 25423 | 3785 | 29208 | 0 |

All native images link and pass DXR validation. Native runtime fit,
peak memory and speed remain unverified. Host installed via local.tar.gz;
previous binary backed up. Installed SHA256:
a2e74b544937cecf9ad8f0e544b29fe63b477ce925c65cb627a2186508cd142f.
Archive SHA256:
1a8ddb39ca0fde2bb9db4a32b916bf81112ca04daaec1c26eb79d8f78384ceb7.
Evidence: HOME/tmp/kcc-stable-v65o.mv5Aaoxx/.

## Ring experiment and architectural constraints

The separate 32-slot producer experiment is rejected. It saves 192
static words but increases generated text by 72 words in a 65961-word
corpus. The experiment passed the selected 354 semantic, 36 compile-only,
82 phase and 392 policy guard checks, but hosted KGEN timing did not
show a benefit. The median wall time was about 341.8 ms (64) versus
344.7 ms (32). Evidence: HOME/tmp/kcc-ring-v65o.QuikKOUy/.
Production retains the 64-slot ring and independent 256-slot KOPT window.
Consider larger windows only with measured optimization and RAM benefits.

## Stable 56K target

The remaining KGEN gap is 3659 words. Do not trade optimization quality
or allocator history for a static size milestone. Establish explicit
register/ABI liveness and conservative operand effects before migrating
halfword stores, terminal return chains, and physical BOTH/skip/arithmetic
rewrites. Remove producer code only after parity is established; retain
allocator-sensitive logic. Keep semantic boundaries and skip slots intact.
The independent read-only audit identifies foldhalfstore (467-word v65n
symbol span), foldboth and helpers (684-word span), and foldplus (945-word
span) as substantial candidates; these are not guaranteed net savings.
KPARSE is separately 4180 words above 56K; do not shift KGEN pressure there.
A stable 64K execution baseline also requires native peak-memory and
execution measurements; static linking alone is insufficient.
