# PDP-6 GCC Phase H: Os relative size rank closure V1932

V1915 increases the single-deletion static CUID exposure limit from
24 to 32. The 32/40/48 focused probes give the same size results;
64 introduces four absolute stack losses. Keep the existing CFG
join, no-call and no-new-edge policy. V1918/V1919 H1024 both DAS
modes PASS,12 changed exclusively Os; nofold -64/-16936704/0,
legacy -64/-16917027/0 resident words/model ticks/peak stack against
V1909. V1920 G462 assembly identical. Os2/256 deficits,18 words.

V1921 unrestricted indexed native18 load selection eliminates size
deficits but V1922 identifies four mixed-align time losses (+36940
ticks each). V1923 selects the existing indexed physical-word shift
path at local Os only for direct declaration origins (PARM_DECL or
VAR_DECL). Retain the native LDB path for other origins and native
stores. Signed extension and the existing physical word contract
remain unchanged. This structural gate preserves mixed-align code.

V1924/V1925 H1024 both DAS modes PASS,12 changed exclusively Os;
nofold -168/-171184622/0, legacy -168/-171202553/0 vs V1915.
Zero absolute losses. V1926 G462 assembly exact. Os227 wins/29 ties/
0 deficits in both modes. O1 zero deficits, O2 154 deficits/12 ties.
Cumulative nofold resident savings1248 words vs V1828 (summed across
profiles, not a single image). O2 code unchanged throughout.

V1927/V1928 initial test layouts did not reach the new path. V1929
corrected the layout but lacked the test exit symbol; V1930 fixes
that fixture error. Reuse existing V202 observer with signed and
unsigned 18-bit fields in direct declaration roots, seven patterns
and all four byte positions. V1931 replay from testkit: eight
profiles,16 AAP/SIMH guest runs PASS,448 marked read intervals,
560 expected physical requests, no additional/reordered requests.
Actual new lowering reached in both global and by-value parameter
accessors. Parameter values checked; their stack accesses were not
independently observed. No new observer or access policy.

Freeze V1923 as private Os reference for further O2 rank work.
Retain all absolute gates, reconcile relative ranks afterward.
Fresh independent KCC comparison and consolidated clean release
remain open. Rebuild with manifest overlays gcse.c, toplev.c, expr.c
on the manifest-complete V1892 root. Production V1454 unchanged.

Manifest PDP6-GCC-PHASE-H-OS-RANK-CLOSURE-20261211-V1932.json
SHA256 e32ab8a699f15b45eed6b03eec65e549e1363b3b5d2044b57ec5f48234187a7c.
