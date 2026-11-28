# KCC v62j: runtime helper linkage and phase identity

KCC 4fccc7e (parent 72f60ef), testkit aa0ba4e0. Date 2026-11-28.

## Defect and correction

An independent replay of all 39 v62i unoptimized sources found three
strict split-phase mismatches (cc.c, cccode.c, ccgen2.c). Only generated
FP helper extern ordering differed. Explicit declaration of a helper
before a conversion also produced duplicate declarations in the split
compiler; declaring it after a conversion could crash integrated KCC
because the backend-created SC_EXTREF had no source-language type.
A same-named static function must not replace the runtime entry point.

SF_GENREF occupies a free existing symbol flag bit. symfind() with
SYM_GENREF interns generated runtime names independently of source
lexical lookup; the ordinary lookup, linkage and macro paths exclude
this namespace. Both FP/integer conversion and wide division/modulus
helper call sites use the same path. outdecl() merges generated
references into matching external declarations/definitions, then emits
source declarations followed by remaining runtime references in their
original generation order. Internal linkage is distinct. No added
symbol fields, sorting buffer, IR format change or graph retention.
The few generated helper symbols can coexist with explicitly declared
symbols until output; final reconciliation scans the global list.

## Validation

- Full registered phase-byte-identity suite: 40 optimized and 40
  unoptimized sources, plus exact wide-string/target-FP transport
  checks. Integrated vs KCPP/KCC1 identity in both modes; integrated
  vs complete KCPP/KPARSE/KGEN/KOPT strict identity in noopt. Optimized
  complete phase path is subject to existing bindopt differences;
  its completion and explicit transport checks pass. No oracle relaxed.
- New semantic fixture: parent installed compiler 22 compiler ICEs;
  candidate 22/22 passes. Explicit before/after declarations and static
  name collision are exercised on the simulated targets.
- New definition fixture: 22/22 codegen checks pass, including no
  extraneous extern for a defined helper. The original semantic fixture
  with an explicit helper definition collided with the test runner's
  unconditional runtime fragments; moved that case to codegen rather
  than changing linker/runtime policy. Native execution of that fixture
  is not claimed.
- Independent installed replay: all 44 new cells pass.
- Historical 1042-cell selection plus existing FP and byte/pointer
  guard sources: 3300 distinct matrix cells, 1814 unique compilation
  commands, all comparison results identical. Successful assembly
  compared byte-for-byte; unsuccessful compilation status, diagnostics
  and any output compared. No changed cells needed replay. This was
  a compilation differential, not 3300 fresh guest executions. No full
  simulator matrix run.

## Native footprint and remaining limits

Matched PDP-6 native objects, same installed v62h/v62i compiler:
ccgen2 text 26366 -> 26341; ccsym-gen 3160 -> 3183;
ccsym-parse 3238 -> 3261; ccout-opt 7185 -> 7255;
ccout-cpp 76 unchanged. Data and BSS unchanged.

Complete v62j native bootstrap rebuilt with the candidate hosted
compiler: all five phases link. DXR2 total text+data+BSS words:

| Phase | v62i | v62j | Delta |
| --- | ---: | ---: | ---: |
| KCC | 6268 | 6268 | 0 |
| KCPP | 30464 | 30466 | 2 |
| KPARSE | 65408 | 65431 | 23 |
| KGEN | 78950 | 78948 | -2 |
| KOPT | 22502 | 22572 | 70 |

Five existing warnings remain. KGEN exceeds 64K by 13412 words;
KPARSE has only 105 words below 64K before OS, stack and heap costs.
Native guest execution not verified; native images not installed.
No DAIMOS source changes. Other concurrent worktree modifications
were preserved. Largest KGEN object is ccgen2 (about 26341 text
words); investigate phase-specific reachable code and data, then
cross-phase partitioning if needed. KPARSE's ccdecl, ccstmt and
cceval are major contributors. A link success is not a RAM fit test.

## Installation and evidence

Evidence directory: $HOME/tmp/kcc-phase-order-v62j.FWPNRm.
Hosted install-v62j/local.tar.gz SHA256:
268f973bc7093d5e6948df9707a73ac0fa361e3fa6497081fc6476e81ae83323.
Installed $PDP10_PREFIX/bin/kcc SHA256:
98c6baf40d1b7641561f0a05e90e8509e8990fecd9dc18a40083dfe0666b4799.
Installed binary compared equal to tested candidate; previous binary
in install-v62j/previous/kcc. Staged native-candidate-v62j/local.tar.gz
(not installed) SHA256:
fc03cae160c437fce849a811736dbef0a1b563d5ab915c0d94f64358193a25e2.
Logs: compare.log, phase-full-v62j.log, assembly-differential-v62j.log
and comparison.tsv under assembly-differential-v62j/, fixture-v2-*
and definition-candidate/, installed-replay-v62j/, native-size/,
native-build-v62j.log and native-build-v62j/.
