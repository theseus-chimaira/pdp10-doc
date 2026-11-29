# Native KCC v63q: function-wide semantic summaries

Compiler c0ed08c, parent d18091f; DAIMOS-testkit 77ec85e;
PDP10-testkit 7b431426.

## Boundary

KPARSE calculates the existing function-wide general wide-integer
division/remainder counts and AC16 preservation decision after the
parser's tree optimization, before KIR graph discovery and allocation.
The integrated compiler shares the same analysis implementation.
KGEN consumes the summary and retains actual register allocation,
frame construction, induction-loop recognition and instruction lowering.

KIR3 (numeric version 3) adds one word at external-definition header
index 19, before the register-symbol IDs. The low 16 bits are four
saturating four-bit counts (signed division, signed remainder, unsigned
division, unsigned remainder). Bits 16 and 17 request AC16 preservation
on PDP-6 through KI10 and on later targets, respectively. All other
bits must be zero. Non-function definitions carry zero. The reader
rejects incompatible format versions, invalid header lengths and
out-of-range summary words.

The two bounded walks retain their existing separate conservative
fallbacks: 128 work entries and a 4096-visit budget. No persistent
analysis table or new tree nodes are allocated. The scratch decision
records both target families in one walk; the positive two- or
three-byte register-pointer increment is the target-dependent case.
Compact KGEN continues to select PDP-6; the historical full
generator may select a different CPU. KPT7 and KPCODED are unchanged.

The divisor classifier now works in unsigned target limbs (36 high
bits and 35 low bits). This avoids wider integer arithmetic on the
native compiler and signed overflow during magnitude formation.
The two VLA metadata node kinds are treated as leaves in the count
walk, matching their existing KIR representation. Already-diagnosed
invalid source is not analyzed.

## Static native DXR image plus BSS (36-bit words)

| Phase | v63p | v63q | Delta |
| --- | ---: | ---: | ---: |
| KCC | 6300 | 6300 | 0 |
| KCPP | 32220 | 32220 | 0 |
| KPARSE | 63842 | 64890 | +1048 |
| KGEN | 71533 | 70450 | -1083 |
| KOPT | 29257 | 29257 | 0 |
| Total | 203152 | 203117 | -35 |

The initial relocation measured KPARSE 64983 words; the unsigned
limb classifier saved another 93. KGEN has saved 8498 words since
v62j (78948), and is still 4914 words above 65536. KPARSE has only
646 words of static headroom. Load base, kernel reservation,
heap and stack are excluded. This is not a demonstration that
either stage can execute in a 64K guest.

## Validation

- 152 compact phase corpus comparisons: KPT7, KPCODED and assembly
  byte-identical. KIR graphs identical after removing the new
  summary word and version difference (20374 external headers).
- Four additional CPU-dependent pointer-stride comparisons,
  with the expected early/late scratch mask; 18 focused PDP-6
  executions in total. The exact signed/unsigned divide-count
  fixture, packed values, wide literals, quoted identifiers and
  VLA parameter-bound regression passed.
- Two malformed summary headers and two incompatible versions
  rejected. The unoptimized division fixture required the ordinary
  runtime/kccrt-dimode-div.s helper; a historical arithmetic sentry
  required support/kcc/insns.h. These were harness omissions, not
  observed changes in generated code.
- Final historical integrated/split gate: 80/80 passed.
- All five native DXRs build and link. Three existing build notes
  remain. KI10 cases select KI10 in preprocessing and parsing,
  but compact KGEN remains PDP-6. Full native compiler guest
  execution and peak process RAM remain unmeasured.

Evidence: HOME/tmp/kcc-fnsummary-v63q.nnDgyk
(native-limbs.log, test-accepted.log, stride-final.log,
phase-final.log, stage.log, local.tar.gz).
Archive SHA256:
06ea820df6199e0548fc4268ba4fb2fc9fa5840d4b2bb5f93813ec6fbcdf8622.

Install KPARSE and KGEN together when promoting the bootstrap.
The archive is staged only; installed bootstrap unchanged.
DAIMOS kernel sources are unchanged.

## Next steps

Do not transfer the 854-word induction group into the current
KPARSE without first freeing space: its gross size alone exceeds
the remaining static headroom. Prioritize KGEN-to-KOPT pointer
conversion/initializer lowering and further parser pruning.
The VLA metadata ownership concern remains open: parser node
storage is reset between external definitions, while metadata
may include types retained through parameter prototypes. The
focused VLA test preserves baseline behavior, but it does not
prove safe reclamation across arbitrary translation units.
No metadata cleanup change is included in v63q.
