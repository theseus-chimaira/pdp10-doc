# Native KCC v64y: normalized VLA address words

Compiler e55b685, parent 3fa3c94. DAIMOS-testkit 0c16b58.
Fix the wide-bound allocation and stride bug discovered in v64x.
Evaluate the original bound expression with its original precision and
side effects, then convert to the target signed address word. Every
realizable object fits that representation. Share extent construction
between parser sizeof and generator allocation; use normalized bound
words for stride multiplication. Convert wide pointer indices before
address arithmetic. Accept pointer increment/decrement with dynamic
array stride and retain the original value for postfix operations.
Remove cctype.c from native KGEN entirely; the historical hosted GEN
retains its source conversion implementation. KIR7 identifies normalized
VLA metadata; present bounds and capture slots must be int words.
Allow empty prototype-only metadata. KPT and KPCODED21 unchanged.

| Phase | v64x | v64y | Delta |
| --- | ---: | ---: | ---: |
| KCC/KCPP | 34952 | 34952 | 0 |
| KPARSE | 60921 | 60993 | +72 |
| KGEN | 62841 | 62387 | -454 |
| KOPT | 28547 | 28547 | 0 |
| Total distinct images | 187261 | 186879 | -382 |

Image plus BSS in words. KGEN is 947 words above 60K and
5043 above 56K; 3149 words of static headroom below 64K.
KPARSE has only 447 words of headroom below 60K.

Validation: full final corpus 180 KPT identities, 164 identical
assembly, 16 deliberately changed or previously rejected cases
(all four VLA fixtures across the two requested target profiles
and optimization modes), 16 PDP-6 guest executions. Focused final
corpus with expanded fixture: 20 comparisons, 8 guest executions,
3 malformed metadata rejections, 2 incompatible version rejections.
The original wide-bound runtime probe passes after the correction.
The 80 integrated/split compiler gate passed before the final reader
change permitting prototype-only metadata; the final corpus and
focused tests cover that correction. The explicit register pointer
fixture exercises a stack-resident pointer, not a physical register
pointer (Set_Register currently excludes pointers).
Native links and all five installed DXR checks passed. Full native
compiler execution and peak heap/stack/time remain unmeasured.

Remaining compiler defect: local variably modified pointer declarations
(e.g. int (*p)[bound()] = a) do not capture bounds when declared.
A separate PDP-6 probe returned 1 because bound() had not run at the
first statement following the declaration. Later stride construction
can reevaluate the expression. Fix declaration-time capture before
further sizing. This is separate from normalized wide VLA array extents.
Evidence HOME/tmp/kcc-vlaptr-capture-v64y.L8LPXd.

Evidence HOME/tmp/kcc-vlaword-v64y.pa8mwA (native-final2.log,
test.log, focused-final2.log, phase.log, stage.log, local.tar.gz).
Full corpus HOME/tmp/kcc-vlaword-v64y.47fh17bv; focused corpus
HOME/tmp/kcc-vlaword-v64y.swp47gf0.
Archive SHA256:
2d18c62760029200506631678b699f9acc9781b252fce2e3e7bd94236fee1563.
Installed matched bootstrap into PDP10_PREFIX.
Rollback HOME/tmp/kcc-bootstrap-before-v64y.8a02Sk/local.tar.gz.
