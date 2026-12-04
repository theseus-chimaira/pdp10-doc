# GCC PDP-6 execution-price adapter v41: raw 72-bit arithmetic

GCC correctness 9a7014ea, pricing 8c751337; testkit 91ea5485.
Continues v40, retaining its tagged runtime libraries and ABI checks.

## Pricing

The Type 166 speed hook distinguishes raw 72-bit DI arithmetic from
native 71-bit arithmetic. Size policy and other CPU profiles are unchanged.
The prices reuse verified component timings; they are conservative nominal
sequence estimates rather than measured mean execution times.

| Register-operand operation | Nominal ticks |
| --- | ---: |
| NEG | 20688 |
| MINUS | 42389 |
| MULT | 265760 |
| UDIV | 10604171 |
| UMOD | 10612873 |
| DIV | 10725657 |
| MOD | 10734359 |

Subtraction accounts for complement, ADD carry and high-word SUB.
Multiplication accounts for three MUL operations and the PDP-6 minimum
signed multiplicand special case. Division models the v36 restoring
loop, 72 iterations, call-site copies, saved AC10..12, and signed or
remainder wrappers. Ordinary memory forms are guarded and include
materialization where required. Raw subtraction checks offsettability.
Positive non-power-of-two constant divisors can receive the general
runtime price. Powers of two, negative or CONST_DOUBLE divisors retain
the existing policy rather than mispricing specialized lowering.
Multiplication by -1 can receive the negate price. Other constant
multiplications retain their existing policy.

Natural O2 instrumentation of the initial candidate observed register
requests for NEG, MINUS, MULT, DIV, MOD, UDIV and UMOD. Their prices are
unchanged in the final candidate. The raw PLUS requests retained their
existing fallback. Positive natural memory-form consumption was not
established. Raw ASHIFTRT, remaining exceptional UNSPEC and comparison
forms, and DF runtime costs remain open. No runtime storage or instruction
changes are introduced by pricing alone.

## Correctness fixes

The new constant-arithmetic fixture initially failed compilation in all
20 configurations, with both v40 and the initial pricing candidate.
Signed division by -2^35 reached expand_divmod with no generated quotient
(compare/add patterns unavailable for raw DI) and passed a null RTL
operand to expand_unop/protect_from_queue. The power-of-two path now
checks the quotient and uses the existing normal division expansion when
necessary. The host-width guard also prevents an invalid host shift
when testing the signed minimum for a wider target mode.

After that correction, the eight AAP configurations exposed a separate
failure in the signed power-of-two bias sequence (-1 / 2). The JCRY0
branch entered a literal-pool AOJA with a relative target that did not
return to the following caller instruction. The raw bias template now
uses an inline JCRY0/JRST/ADDI continuation. Its declared length is six
instructions instead of four; this is a correctness-required change,
not a pricing optimization. Both corrections are committed separately
from the price adapter.

## Validation

The new fixture uses independent Python integer oracles for the high and
low physical words, 20 input pairs, and 49 constant operations. It checks
980 results per configuration, including +/-128, +/-2^35, powers of two,
limb/sign boundaries and large constants. Undefined signed minimum/-1
is excluded. It verifies the actual tagged raw runtime and independently
replays linked images. Five CPU/backend combinations run at O0/O1/O2/Os:
base tuned for PDP-6 on AAP, native PDP-6 on AAP and SIMH, KA10 on SIMH,
and KI10 on SIMH.

| Final validation | Result |
| --- | --- |
| Constant arithmetic, correction-only | 20/20; 19600 checks |
| Constant arithmetic, corrected and priced | 20/20; 19600 checks |
| Existing raw arithmetic | 20/20 |
| Existing raw division | 20/20 |
| Existing raw checked runtime | 960/960 |
| Focused native/base AAP division, modulo, trap and shift matrix | 248/248 |
| Testkit script ownership | 717 scripts; zero issues |

All 20 correction-only vs priced constant-test DXR pairs are identical.
All 1000 final existing raw-test DXR pairs are identical to v40. Thus
these fixtures demonstrate price-hook reachability and no code-generation
regression, but no measured speed or resident-size gain from pricing.
The full native matrix has not been rerun in v41.

Evidence: $HOME/tmp/gcc-pdp6-raw-cost-v41.AaGkSMVh (private build and
prefixes, logs, GDB traces, paired comparisons, native-focus-v41-aap-v1).
The v40 private installed prefix was not changed; its build tree was
reused. Candidate and correction-only cc1 SHA256 respectively:

```
418284829cb3bd80baf1cddb2e66c07bb51a6a81f505f8713212eaae469ebb4a
77162d46c21be0fbcfaebc7dfe9734132aa5d52674b04571c5f3c49eb37be222
```

The raw and native libgcc archives are unchanged from v40. Raw SHA256:
22c483271e67d64a05227412088595fb11981dc31f93c01df06a3f89e5e8409d.
Existing pending native arithmetic changes remain uncommitted; no DAIMOS
source change, production installation or push. Deployment is not ready.
