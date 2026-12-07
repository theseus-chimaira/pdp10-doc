# PDP-6 GCC carry overlap repair v248

Two anonymous carry patterns (generated codes 135 and 136) wrote
the output before consuming operand 2 or its address. Strict
constrain_operands(1) accepted six unsafe placements per profile.
The actual old output gives incorrect sum/carry for register and
indexed-memory overlaps. This is a post-reload constraint defect;
no natural failing C case was identified in the retained corpus.

Split each pattern into a tied in-place alternative (five words,
no redundant MOVE) and a separate earlyclobber alternative (six
words). Keep the late carry output unconstrained against consumed
inputs. Code 134 is unchanged. Actual recognizer and constraint
checks: 25 cases each for old/new, four base/PDP6 71/72 profiles,
200 total; new rejects all 24 unsafe placements. Five current
alternatives have direct sequence witnesses. All 64 profile states
and 563 generated codes unchanged. Only two MD definitions change;
insn-output.c and insn-attrtab.c change; insn-extract.c source line
labels change. The recognition and lowering tables are unchanged.

44 new and 44 old safe guest runs, 4864 result checks per version.
24 old semantic failures and 24 positive controls for the actual
wrong results, in both AAP and SIMH. All 68 images/maps and logs
revalidated with independent encoding and link replay. The 924
retained natural C assemblies are identical; repeat artifact audit
identical. No natural failing C case, no new pulse timing claim.

New private v248 compiler, inherited archive bytes and V8 DAS.
Do not claim current runtime, internal provenance or static context
closure until rebind. Previous 347 witnesses are retained from v240;
five newly checked paths give 352/379 candidate witnesses, 27
unwitnessed (plus four empty and one split-only path). All prior
283 semantic reviews, 121 dynamic and 104 lowering roots remain.
Live DAS/DSH/libc drift recorded separately. No install or commit.

Registered tests: tools/test-gcc-pdp6-carry-overlap-v248.py and tools/audit-gcc-pdp6-carry-natural-v248.py.
Private work: /home/theseus/tmp/gcc-carry-v248.H6LmXQIx.
Manifest: PDP6-GCC-CARRY-REPAIR-FINAL-20261207-V248.json.
SHA256: 2aeb1e720f256b39c3b801b5a7629e8896d14e3383f332e8cb36f5bcade2e629.
source_complete=false, deployment_ready=false.
