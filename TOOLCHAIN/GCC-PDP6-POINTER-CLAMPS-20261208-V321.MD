# GCC PDP-6 pointer, shift and clamp coverage v321

Complete the outstanding bounded dynamic root tests on
unchanged private v301. Codes363/418/420/613-616. Four
base/PDP-6 native71/raw72 profiles, 312 accepted printer
cases and 144 intentional peephole guard rejections, no
length deviations. Constant ADJBP counts +/-2,7,19; canonical
local pointers of sizes 1/6/7/8/9/16/18/36, first and last
positions, address zero/interior/last; tied/disjoint register
and direct memory. Correct initial oracle for raw positive
IBP rollover: carry can propagate from Y into index bits,
unlike the backwards emulation's Y-only adjustment. No
out-of-object C pointer semantics claim. Shift fusion tested
with nonoverflowing signed inputs. Four late clamp peepholes
exercise the real generated peephole() matcher, verify
rewritten instruction chain, extract actual operands and print
the result. AC0 and limits outside -1..1 correctly reject.
156 positive and 14 negative groups pass on both models:
340 successful outcomes and 5112 positive vector/model checks.
Delete 2715 obsolete first-attempt files. One manual test
registered; 36 existing ownership issues.

Manifest PDP6-GCC-POINTER-CLAMPS-20261208-V321.json.
SHA256 63fe753cfc203659a172eaeec3c511f8235f9301bb67116f5f71406364a108c4.

Reconcile original 121 dynamic IDs, 38 prior bounded
observations and 83 v313-v321 obligations, with no omission
or duplicate. 115 bounded PASS, four confirmed failing
roots (100/101/147/390), two direct mismatches requiring
metadata-domain/reachability investigation (56/57).
Zero outstanding roots without a bounded test or failure
reproduction. This does not imply full dynamic-context
qualification. The original source ledger also contains 387
other obligations (semantic and lowering), plus independent
instruction forms/cost and deployment gates. Do not equate
bounded dynamic coverage with complete v300 or Phase G.

Dynamic ledger manifest:
PDP6-GCC-DYNAMIC-COVERAGE-LEDGER-20261208-V321.json.
SHA256 65563b6c3da5b82c5fc46288952a6e911a5a4ea8ccbe65140d99a98f0ce299d1.

User's requested 53-root test-first milestone is reached.
Next combined target repair, investigate metadata candidates,
reconcile measured conservative lengths and resolve all
36 ownership issues across 18 scripts. Rebuild a private
candidate and revalidate affected contexts. No target repair,
installation, commit or KA10 work in this block.
source_complete=false, deployment_ready=false.
