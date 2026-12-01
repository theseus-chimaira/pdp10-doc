# KCC parser consolidation v67d (2026-12-01)

## Objective and measured result

The target is 55 Kiwords (56,320 decimal words) of total static
TEXT + DATA + BSS, not merely a 55K text segment. Retain the v67c
KGEN allocation boundary and do not inflate the intermediate formats.

Native DXR linker section census (36-bit words), measured by relinking
with an instrumented linker and comparing every resulting DXR byte
against the ordinary build:

| Phase | TEXT | DATA | BSS | Static |
|---|---:|---:|---:|---:|
| KCC/KCPP | 32843 | 794 | 3125 | 36762 |
| KPARSE v67c | 60210 | 1075 | 2283 | 63568 |
| KPARSE v67d | 57162 | 1075 | 2283 | 60520 |
| KGEN | 54652 | 588 | 1063 | 56303 |
| KOPT | 25421 | 765 | 3805 | 29991 |

KPARSE saves 3,048 words (4.8% of its baseline), achieving 42.1% of
the required 7,248-word reduction. The remaining gap is 4,200 words.
No other phase grows. KPARSE TEXT is below 56K by 182 words, but its
total static footprint is not yet below 56K.

With the v67c loader formula (static + 1040, rounded to 1024 words),
the hypothetical 64K process now starts KPARSE in 61K rather than
64K, leaving 3K instead of zero for heap growth. This is a capacity
calculation, not measured native peak consumption.

## Consolidation

- Shared bounded ABI graph scanner for leaf detection, DImode
  detection, parameter presence and saturating reference counts.
  Shared node-edge classifier, including the tail, modification,
  direct-use and post-query scans. The 128-entry worklist, 4096
  visit bound and conservative rejection policies are retained.
- Reuse complete type predicates and wide constant extraction in
  the parser, including their null guards.
- Share native signed/unsigned integer folding, canonical wide
  constant operations and the three-way comparison result mapping.
  Native floating addition/subtraction uses the available 71-bit
  pair to hold the 65-bit guard/round/sticky accumulator; hosted
  builds retain the two-limb implementation.
- Consolidate the parser's small node constructors, KIR word writer,
  declaration base-type specifier combinations and implicit builtin
  function prototype installation. Preserve KPT/KIR/KPCODE formats.

Native evaluator bug fixes were required by direct guest tests of
the production evaluator. The previous widening cast selected
extension from the destination signedness rather than the source.
A signed negative word must sign-extend even when converted to
unsigned long long; an unsigned word must zero-extend even when
converted to signed long long. Correct the canonical high word.

The previous native folder also diagnosed a valid unsigned word
subtraction crossing bit 35, and a valid signed wide addition
carrying across bit 35. Native AR overflow is a signed word-local
flag; it is not an overflow oracle for unsigned arithmetic or
71-bit arithmetic. Consume the flag but do not use it to diagnose
these cases. Wide constant folding matches the hosted modular
representation. This does not add a separate exact 71-bit signed
overflow diagnostic.

## Verification

- All five native DXR checks pass; KCC and KCPP remain identical.
- Full hosted phase byte identity passes including 138 input/mode
  combinations, 24 separate-TU, 24 identifier and 24 UCN profiles,
  180 constraint and 40 limit diagnostics. Last subsequent source
  changes only affect the native overflow check and comments.
- New testkit native evaluator regression executes extracted production
  evalbinop and evalcast with actual native 36/71-bit arithmetic on
  PDP-6, 326 cases each in -O and -n. All 652 pass.
  Baseline fails case 9 (signed-to-unsigned-wide extension); baseline
  with only widening corrected fails case 228 (unsigned subtraction);
  baseline with both fixes fails case 253 (wide cross-half addition).
- Existing native FP core rational-oracle test passes 1024 cases each
  in -O and -n on PDP-6. All 2048 pass.
- Existing native build warnings are not claimed eliminated. Native
  full compiler execution, peak memory and execution time have not
  been measured. No installation or commit was performed.

Evidence: TMPDIR/kcc-parse-v67d.Znye1h, including the v67c patch
and baseline copies, native-final-v67d.log, final DXRs/maps,
identity-final-v67d.log, native-eval-final-v67d.log,
native-fp-v67d.log and the three failing baseline logs.

## Remaining work

Local consolidation is not exhausted, but the next substantial
reduction should examine the native parser driver (cc-parse: 3,122
text words). KCC already interprets frontend options before launching
KPARSE. Move normalized launch settings upstream rather than parse
them twice. Preserve standalone KPARSE usage, indirect argument
files, multi-input semantics and diagnostics. Do not remove CLI
features simply to reduce size. A separate launcher or versioned
configuration record may be appropriate; measure both phases and
account for any extra launch or stream overhead.

UCN identifier validation/canonicalization is another candidate:
KCPP already canonicalizes preprocessing symbol identities and
validates UCNs, while KPARSE currently decodes spelling again.
Transfer only a canonical full name after macro expansion, preserving
long-name identity, __func__, raw preprocessing spelling and the
cooked stream's structural checks. This is not yet implemented.
Earlier keyword, attribute, integer and floating lexical relocation
is already complete; prior character/string relocation experiments
were not economical. Avoid repeating them without new evidence.
