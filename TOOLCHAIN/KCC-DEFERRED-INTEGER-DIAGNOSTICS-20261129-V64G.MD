# Native KCC v64g: deferred integer diagnostic relocation

Compiler 100e365, parent e21c9e7; DAIMOS-testkit e4eeca0;
PDP10-testkit 2bef3540. See KCC-INLINE-NUMERIC-ESCAPES-20261129-V64E.MD
and KCC-RELOCATION-OPPORTUNITIES-20261129-V63Q.MD.

KCPP now translates integer diagnostic status bits into ordered
lexical error events. Reuse attribute event tag 252: event 11
contains literal diagnostic text, events 12 and 13 contain
the original spelling for malformed hexadecimal and binary
constants. KPARSE reports the events only when consumed by
the ordinary lexer, not during raw ignored-attribute scanning.
The spelling-dependent cases retain their two format strings
in KPARSE to avoid constructing a temporary message in KCPP.
The integrated lexer retains its original diagnostic policy.

KPTB integer descriptors contain a type code and five octets
of value, plus five high-word octets for LL/ULL. The status
mask and conditional spelling are removed. Narrow/wide
payload lengths are six/eleven octets. Reader validates exact
length, type code, and target limb widths. The obsolete tag
251 (attribute integer diagnostic) is removed. GNU size
attributes now emit errors using the already decoded status
rather than converting their integer argument twice.
Floating descriptors are unchanged. KIR3 and KPCODED are
unchanged. KPTA and KPTB are incompatible; install KCPP and
KPARSE together.

## Static native DXR image plus BSS (36-bit words)

| Phase | v64e | v64g | Delta |
| --- | ---: | ---: | ---: |
| KCC | 6300 | 6300 | 0 |
| KCPP | 33570 | 33681 | +111 |
| KPARSE | 60414 | 60267 | -147 |
| KGEN | 70450 | 70450 | 0 |
| KOPT | 29257 | 29257 | 0 |
| Total | 199991 | 199955 | -36 |

Cost ratio 111/147 = 0.755. Accepted for this one relocation
under the user's explicit relaxation of the previous threshold;
the temporary working ceiling was approximately 1.0, with
combined footprint reduction preferred. This does not amend
the ordinary approval threshold in the persistent policy.

KPARSE has 5269 words static headroom within 64K, 1173 below
the hard static ceiling of 61440 and 2923 above the soft
target of 57344. Cumulative reduction since v63t is 4252
parser words, with KCPP only eight words larger. The combined
image/BSS/stack limit remains 65536. KCC, KGEN and KOPT
executables are byte-identical to v64e.

## Rejected C++ attribute scanner alternatives (v64f)

Isolated evidence HOME/tmp/kcc-cxxattr-v64f.PK4hZM:
completion.diff, barrier.diff, event.diff, pair.diff and
corresponding native logs. All four builds used v64e as baseline.

| Encoding | KCPP delta | KPARSE delta |
| --- | ---: | ---: |
| Dedicated completion record | +32 | +17 |
| Existing barrier with pending first bracket | +54 | -27 |
| Existing event completion record | +38 | +4 |
| Collapsed bracket pair | +41 | -19 |

The best parser saving costs twice as many producer words.
No C++ attribute scanner change accepted. These measurements
are build experiments, not completed semantic validation.

## Validation

- 132 KIR/KPCODE/assembly byte-identities, 12 generated PDP-6
  executions, and independent transformation checks for all
  43036 integer records in the valid differential corpus.
- 25 diagnostic comparisons, 13 malformed record rejections,
  two incompatible stream version rejections.
- Full integrated/split gate: 80/80 passed.
- All five native DXRs build and link.
- Corpus KPT bytes 17057154 -> 17014118 (-43036). Invalid
  source can have larger diagnostic payloads; the ordinary
  valid integer record is one byte shorter.
- Final source cleanup removes an unused macro and updates
  comments; final native rebuild confirms unchanged sizes.

Evidence HOME/tmp/kcc-intdiag-v64g.0pm1KS (native.log,
native-final.log, test.log, phase.log, stage.log, local.tar.gz).
Archive SHA256:
cdd11456852cc3b562859913672dc9821ae512cf7281b0caca6449c83c62993b.
Staged only; installed bootstrap unchanged. Complete native
compiler execution and peak runtime memory/speed unmeasured.

This concludes the extra KPARSE-to-KCPP relocation pass.
The next KGEN-to-KPARSE work should use the measured 1173
words of margin below the hard static ceiling, not the full
5269 words remaining within the combined 64K limit.
