# KCC v65u: legacy block-static declaration compatibility

KCC 1203151; PDP10-testkit 955a0e3d; parent 25165eb.
All changes are on kcc-repair-20261130-v65s. Shared main and the
shared toolchain installation remain untouched.

## Diagnosis and compatibility contract

The historical 920625-2.c source contains two block-scope static
void freeReturnStruct(void) declarations followed by a parameterless
implicit-int definition. The historical target GCC accepts this
legacy form and emits a single external linkage identity. KCC
already diagnoses block-scope static function declarations and
treats them as extern; the retained expired declaration subsequently
caused the incompatible-return diagnostic.

KCC now records parser-only provenance on a linkage identity first
introduced by the GNU block-static extension. Repeated such
declarations retain that provenance; an ordinary declaration clears
it. A parameterless old-style implicit-int definition can supersede
an exclusively legacy, expired void(void) declaration, with an
explicit warning. Argument passing and already emitted assembler
references remain unchanged; calls through the void declaration
cannot consume the return value. Later callers see the actual int
result. This is a deliberately bounded compatibility rule, not
general acceptance of incompatible declarations under ISO C.

Ordinary extern, visible file-scope declarations, explicit
incompatible definitions, nonmatching parameter lists, different
return types and strict-language conflicts remain errors. No
assembler name, symbol structure size, KIR7 or KPCODED v26 change.

## Verification

- 22 original 920625-2.c code-generation cells pass, unchanged source.
- 22 new semantic executions: direct and indirect void-declared calls
  followed by a correctly typed integer-result call.
- 288 GNU/strict diagnostic and symbol-export controls.
- Eight actual complete KCPP/KPARSE/KGEN/KOPT executions on four CPUs
  in both optimization modes.
- 224 existing scope/linkage checks and 320 hidden-prototype checks.
- 82 integrated/split-phase identities.
- 392 policy guard keys/statuses identical (140 pass, 252 policy_fail).

Exact transition manifest:
pdp10-testkit/manifests/PDP10-KCC-LEGACY-BLOCKSTATIC-REPLAY-20261130-v65u.tsv.
Configured actionable failures: 396 (12 compile, zero link, 252 policy,
132 other runtime, zero timeout). Historical raw audit and 2008
unsupported cells remain intact.

## Native footprint and staging

Decimal 36-bit words, same configuration as v65t:

| Phase | Image | BSS | Total | Delta v65t |
| --- | ---: | ---: | ---: | ---: |
| KCC/KCPP | 31850 | 3464 | 35314 | 0 |
| KPARSE | 58586 | 3301 | 61887 | +78 |
| KGEN | 59214 | 1400 | 60614 | 0 |
| KOPT | 26001 | 3785 | 29786 | 0 |

All native images link and pass DXR validation. Native compiler
execution and dynamic RAM remain unverified. Size optimization
remains suspended during failure repair. Producer ring 64 and
KOPT window 256 unchanged.

Evidence: $HOME/tmp/kcc-decl-v65u.YgP5XayJ/.
Host package install-v65u/local.tar.gz SHA256:
e03ec08cb742cf06aeef27a00d3a9ddc801f523d35a10d9a50b5fcb8cbea2e3f.
Installed only into isolated prefix-v65u; executable SHA256:
c83113bbf094461fa302669a505a3758586583e0d3342acad5c1487a8c5bf990.
Shared PDP10_PREFIX remains v65q.

## Remaining compilation work

Eight builtin-noret-1.c cells remain: implicit _exit declaration,
later static definition, and the actual nonreturning-call oracle.
Late static linkage must preserve already emitted references while
remaining local to the translation unit and not colliding with
runtime-generated external references. Do not treat all implicit
declarations as interchangeable with arbitrary subsequent types.
The four math-library cells require genuine pow/floor implementations.
Neither group was repaired or reclassified in v65u.
