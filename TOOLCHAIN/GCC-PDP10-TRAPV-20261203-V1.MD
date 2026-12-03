# PDP-10 checked signed arithmetic: GCC and libgcc correctness

GCC commit 0c8e5212; testkit f107702f. This correctness work takes
priority over the next Type 166 execution-price milestone.

## Compiler

The v9 live-result preincrement report identified an unresolved
-ftrapv concern. The v20 reproducer confirms that the fault predates
the new preincrement lowering: checked arithmetic optabs emit libcalls
with ordinary arithmetic REG_EQUAL notes and const-call semantics.
CSE replaces these with unchecked arithmetic. O0 also loses some
checks. A discarded arithmetic expression can disappear before RTL.
Tree reassociation can eliminate an intermediate overflow.

Checked integral binary and unary libcalls now use normal call
semantics, without an unchecked arithmetic equivalence note. The
checked absolute-value optab has its corresponding libfunc. Signed
addition, subtraction, multiplication, negation and absolute value
are observable operations under -ftrapv; tree construction and
discarded-result expansion retain them. Nonconstant checked signed
arithmetic is not reassociated or factored by fold. Ordinary arithmetic
and literal constant folding retain their existing policy.

## Runtime

The previous multiplication sign-only test could accept same-sign
wrapped products. The PDP-10 checked helpers now test bounds before
the operation, including the minimum signed integer and subtraction
without an overflowing intermediate negation. Wide bounds use the
selected 71- or 72-bit precision, not the storage size. The bare
checked helpers reference public abort instead of the obsolete
self-contained infinite-loop failure path; relocatable DOBJ and
DARC linking now support this reference. Other libgcc routines are
unchanged. This is a correctness correction, not a checked-arithmetic
speed optimization.

## Validation

tools/test-gcc-pdp6-trapv-v20.py is registered in SPECIAL_TESTS.tsv.
It uses exact host-integer reference values and an assembly abort
oracle that records entry before halting. Normal returns and abort
entries have distinct expected outcomes. The final matrix covers
48 cases per precision (36 and 71 bits), native PDP-6 and portable
base code, O0/O1/O2/Os, 768 cells total. Cases include extrema,
same-sign overflow, safe and overflowing pre/post updates, volatile
memory updates with safe-result and writeback checks, cancellation,
discarded results, negation and absolute value.

Initial 640/640 direct-helper and 640/640 rebuilt-archive runs pass;
expanded 768/768 rebuilt-archive run passes. Full libgcc.a build
succeeds. The compiler-only ordinary regression comparison against
v19 (same installed runtime) is 872/872 pass, with identical assembly,
resident and object words, ticks, and instruction intervals. Both
rebuilt archives also pass all 872 ordinary semantic cells, with
identical code generation and all four measured metrics. The rebuilt
baseline and candidate differ in exactly the ten checked helper
objects; the other 46 members are byte-identical. Candidate archive
rebuild reproduced its bytes exactly. Script ownership: 699, zero
issues.

| Ordinary sweep | Resident words | Object words | Logical ticks | Intervals |
| --- | ---: | ---: | ---: | ---: |
| Installed archive, either compiler | 934492 | 428256 | 30948787123 | 4412526 |
| Rebuilt archive, either compiler | 935208 | 428256 | 32532092265 | 4608828 |

All measured intervals are priced. Rebuilt-archive comparison with
the installed archive exposes 40 existing floating-point cells with
increased resident words and execution time. The same regression is
present in the pre-correction rebuild, not caused by the trapping
arithmetic fix. The floating-point runtime code-generation difference
requires investigation before deployment. No performance gain or new
instruction timing calibration is claimed here.

Evidence: HOME/tmp/gcc-pdp6-trapv-v20.Q4pkkk6p; final archive oracle
HOME/tmp/gcc-pdp6-trapv-v20._azh791y. Candidate cc1 SHA256:
704a524d559cfa5153883930249848d3051940b4b3abe517976c7de500524df3
Baseline cc1 is the v19 candidate, SHA256:
fbba296d1b4b25376f4756746db2af1d86974ee5bd4dfff043c80fa1cc47be91
Rebuilt candidate archive SHA256:
3dd10947237152b39ef4be7332c26cf90e867032ad8aab48e206012b23897781
Rebuilt baseline archive SHA256:
497c65ea3f93b95670bca4122b86a98c047f5ba4a542e408a5a7440279770093

Both compilers still contain the unrelated, outstanding native
subtraction/division worktree changes. Clean-only validation is
pending. Scope is the tested 36/71-bit dynamic signed arithmetic;
this is not an exhaustive audit of every GCC -ftrapv transformation,
constant-expression overflow, narrow-type conversion, or the 72-bit
runtime ABI. No installed tools or DAIMOS source were changed.
Deployment remains NOT READY.
