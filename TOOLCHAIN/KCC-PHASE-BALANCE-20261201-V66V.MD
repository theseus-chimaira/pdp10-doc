# Native KCC phase balance (v66v)

Baseline: KCC v66u, f0e89fd. The text ceiling is 57344 (56K)
36-bit words per phase. It is an additional explicit text metric;
the 56K preferred and 60K hard static image+BSS targets in the
relocation roadmap, and the 64K overall RAM budget, still apply.
Measure peak stack and heap separately before declaring native fit.

## Linked sections

Clean native baseline and rebuilt v66v candidate, decimal words.
KCC and KCPP use the same executable image.

| Phase | Baseline text | Candidate text | Data | BSS | Candidate static | Text delta |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| KCC/KCPP | 32953 | 32944 | 794 | 3125 | 36863 | -9 |
| KPARSE | 61177 | 61178 | 1075 | 2283 | 64536 | +1 |
| KGEN | 59031 | 58932 | 886 | 1433 | 61251 | -99 |
| KOPT | 25532 | 25598 | 765 | 3805 | 30168 | +66 |
| Total text | 178693 | 178652 | | | | -41 |

Text/data/BSS were reported by a temporary instrumented DLINK
copy using the normal native link inputs. Each measured DXR was
byte-identical to its normal-linker counterpart and passed dxrcheck.
Data and BSS did not change. Small text changes in the other phases
are measured rebuild effects, not relocation of those phases.

KGEN remains 1588 words above the text ceiling and 3907 above the
preferred static target. KOPT has 31746 words of text capacity.
KPARSE is 3834 text words over the ceiling and its static footprint
leaves only 1000 words before the nominal 64K limit. Neither that
arithmetic nor the DXR checks establish adequate runtime headroom.

## Finalized negative byte-pointer operation

KGEN's gbyteptrconstminus() and gincdec() share
ASM_BYTEPTR_MINUS_V66V, KPCODED ASM operation 37 with four words:
operation, assigned physical AC, positive byte count, bytes/word.
The producer retains type/stride calculation, register ownership,
profitability checks, and target selection. KOPT's shared emitter
also serves integrated code generation. It computes the whole-word
backward adjustment by quotient and remainder (no rounded-up count
overflow), saves the pointer in real stack memory, adjusts its right
half using reserved AC16, restores the pointer, and emits trailing
IBPs. The stack is balanced within the fragment, so KGEN does not
track the temporary push/pop in stackoffset. The function prologue
continues to preserve AC16. Hardware ADJBP and other existing paths
remain unchanged. No new persistent data or BSS is introduced.

KPCODED 31 distinguishes the extended producer format; the reader
continues to accept versions 27 through 30. Rebuild the phases as a
set when installing. Historical compatibility tests now recognize
30 and 31 and test both 27 and 30 short streams. The previous
hard-coded version check failed before that correction.

## Verification

- 32 actual split-pipeline semantic executions (PDP-6, KA10, KI10,
  KS10; optimized and unoptimized; four pointer fixtures).
- The new register-pointer regression uses ABI parameters, verifies
  prefix/postfix old/new values at every byte/halfword position, and
  checks real preserved-AC records on the three early CPUs.
- Five invalid operands rejected on each early CPU (15 negative tests).
- Full phase byte-identity gate passed (69 inputs per optimization
  mode, 24 separate-translation-unit executions, 24 identifier and
  24 UCN linkage profiles, 180 constraint and 40 limit diagnostics).
- Native images built and passed structural checks. Native compiler
  execution, peak memory, execution-time measurement and the full
  compiler matrix are outside this verification run.

## Remaining relocation work

The next reduction should concentrate on larger self-contained
machine-output fragments, notably the remaining fixed ABI and
static-initializer output. Keep allocator-visible effects and tree
semantics in KGEN. Re-measure function spans and net savings before
moving them. Do not duplicate register allocation or CSE in KOPT.
After KGEN reaches the text target, address KPARSE's text and
particularly its inadequate runtime headroom; moving parser-only
work into KCPP is preferable to making KGEN grow again.
