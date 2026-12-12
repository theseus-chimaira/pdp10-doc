# DSH C-only argument buffer V309/V310

User explicitly excludes further C-to-assembly conversion. Private
experiments based on V308, V303 c6bb078f source branch unchanged.
No new native ASM or toolchain transforms; reuse existing V300/V301.
No resource-limit, fixed1024-word stack reserve, kernel or linker change.

V309 local buffer census (exact V308 24-word control object reproduced):

| Local words | Image | BRK peak | Rounded VM | SP peak |
| ---: | ---: | ---: | ---: | ---: |
|24|10586|13390|14336|13012|
|48|10586|13364|14336|13108|
|72|10586|13338|14336|13204|
|96|10586|13312|13312|13300|

Each new distinct V245 case11 PASS, no invalid observer diagnostics.
96 reaches13KW but only12 words observed stack margin; reject as
selection, no full depth guarantee. 48/72 leave204/108 words margin.

V310 uses one120-word automatic extension in main plus24 local words
per command. Two BSS pointers for storage and current owner. One owner
at a time; nested nonowners use the ordinary heap. All cleanup paths
release ownership after freeing heap records. No extra per-frame
storage or reduced argument bound. Native flat pointer comparison as
V308; startup reclaim and DATA execution caveats remain.
Image10633/TEXT10357/DATA276/BSS1638, initial13311/floor13312;
+47 image/+2 non-reserve BSS, retune reserve1471->1422. Combined lower
reserve1692. Both V245 cases11 PASS, BRK13312/external live0/VM13312/
SP13132,889 stable returns, min lower free29, no invalid diagnostics.
Observed stack margin180. Actual mapped peak drops14KW->13KW for both
workloads. 78 raw words saved vs V308, 1022 vs V287; remaining1024
words to12KW. This trades otherwise unused stack capacity for heap
payload, not a smaller executable. No universal peak bound.

Existing V208 LOCAL and nested SOURCE scope run40 checks PASS,
BRK/VM13312,SP13003,542 returns, no invalid diagnostics. Profile run
38 PASS then bg-source-wait-03 timeout; no invalid observer diagnostics.
Historical WAIT timeouts occur also in older baselines; attribution
unresolved. No full profile acceptance. Exact independent V310 replay
SHA256 db86e2e83e5433d5579d41d6b3208e4e98c8848aa3210560cfc235607e8261cb.
Full stack depth, allocation refusal, swap, post-init reachability,
standard/KCC/overlay, physical and release acceptance remain open;
existing Policy coverage required before integration. No install or merge.
Research sources, input hashes, scripts and SQLite/TSV tables in
DAIMOS tools research/p10super-v309-v310/. Evidence HOME/tmp/
dsh-c-pressure-20261210-v309.5FC6FE and
dsh-shared-argv-20261210-v310.gKLEsF.
