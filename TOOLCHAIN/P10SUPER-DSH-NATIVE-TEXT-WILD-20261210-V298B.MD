# DSH packed text and wildcard experiments V298B

Scope: private GCC minimal PDP-6, based on V297 1ec68c42.
Target <=12288 peak logical VM words, RAM before execution cost.
No compiler, assembler, kernel, resource-limit, install or production
merge changes. V298B worktree isolated when concurrent V298 edits
appeared in the old V297 worktree; no other branch is qualified here.

## Selected changes

A004: replace packed-only text module by native reader, preserving
portable libc/text.c for other profiles. TEXT168->115, no DATA/BSS.
Common private read dispatch preserves shared FD request sizes,
16-word buffered refill, EOF/error, overflow drain and padding.
Preserve callee-saved ACs, full unsigned capacity checks. V90 existing
reader fixture C/ASM both SIMH/AAP PASS. No new equivalence verifier.

A005: compare C and ASM range wildcard matcher. Baseline72 words;
combined C condition71 (size only); ASM61 plus6-word compiler call
adapter67, V78 speed fixture passes both models; unified C loop60,
selected. Direct external ASM without adapter not measured. On matched
V78 AAP speed fixture ASM80281/C80881 steps including setup; no exact
whole-shell speed claim. Preserve quoted wildcard semantics, range
bounds and retries. Reuse existing V78 independent dynamic-programming
oracle:12128 host comparisons,548 each native model PASS. V233 finite
VFS/alias/glob fixture with native truncation PASS on both models.

| Image | Words | BSS | Initial VM | Gain vs V287 |
| --- | ---: | ---: | ---: | ---: |
| V287 |11273|998|13311|0|
| V297 |11227|998|13265|46|
| V298B |11154|998|13192|119|
| V298B reserve904 |11154|1117|13311|119|

Raw objects save65 words vs V297; fold plan21 rows/45 words ->23/53,
additional8 linked words; net73. Exact normal build matches candidate
objects and formatted C rebuild DXR hash. Commit04c56fed on branch
experiment/dsh-v298b-native-text-20261210-v1. DXR SHA256:
faab43442a3f0338e49ad4163daf28381a327b3ac115189224652f1d39525a42.

## Peak memory

Existing V277/V244 observer rebound to exact DXR; unchanged V245
repeated and distinct independent live payload cases. Each11 PASS,
879 heap observations, no invalid heap or stack diagnostics.
785 reserve: BRK14334/live1022/VM14336/SP13020 unchanged vs V287.
Reinvest119 words in reserve785->904, same initial13311/floor13312.
Both retuned cases BRK14219/live907/VM14336/SP13020, no invalid
observer diagnostics. Raw peak115 words lower, page count unchanged;
1931 BRK words remain to12KW. Retune normal build byte-identical to
independent link. Branch experiment/dsh-v298b-reserve-20261210-v1,
commit172e54c3. DXR SHA256:
3404893a4ccfd2a2cd9f8b09fc8b8c7a59995406cd41c30bdd7d2c5d479e77f4.
Full release/physical/standard/KCC/overlay matrix not run.

Testkit222904f daimos-dsh-native-text-wild-20261210-v298b.sh.
Database daimos-tools/research/p10super-v298b/data/dsh-functions-v298b.sqlite3;
prior function spans still refer to V287, new candidate/measurement/
pressure tables preserve V298B outcomes. Evidence HOME/tmp/
p10super-dsh-native-20261210-v298.22VCQO and
HOME/tmp/dsh-native-text-wild-v298b.QPAKil.
Next focus on allocator and packed postfix traversal/expansion leaves,
then larger structural costs; no blanket replacement of complex C.
