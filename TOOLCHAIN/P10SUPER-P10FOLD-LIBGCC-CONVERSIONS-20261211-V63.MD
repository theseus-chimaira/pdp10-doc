# Libgcc full zero-cost folding witness V63

2026-12-11. Research only; production integration deferred. V62
archive manifests and input hashes reused, no new archive modification.
Extend V61 double arithmetic witness with native71/raw72 signed and
unsigned wide division/remainder and float/double integer conversions.
Volatile operands keep actual helper calls; tests include positive and
negative fractional values, a 40-bit integer magnitude, zero double
arithmetic, positive and negative double arithmetic. No exhaustive
arithmetic or raw72 ABI qualification.

## Paired DXR results (decimal words)

| Multilib | Selected members | DAS -F -C reference | Folded | Runner reference | Folded | BSS |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Base native71 |12|1216|1187|1218|1189|530|
| PDP-6 native71 |12|920|888|922|890|530|
| Base raw72 |10|1089|1060|1091|1062|530|
| PDP-6 raw72 |10|793|761|795|763|530|

Original archive extraction order reconstructed from symbol map and
V62 member definitions. Explicit reference reproduces archive image
and map byte-identically for all four multilibs and both assembler
configurations. Regenerate min1 V49 fold plans for selected members.
All V62 aggregate null-cost potential (29/32 words) realized in this
fixture; do not infer savings for every application or that every
instruction path was executed. No new retained JRSTs or BSS growth.

Initial p10run test passed arithmetic but failed exact image comparison:
runner uses as -c without DAS -F -C. Fixture root TEXT differs by two
words, runtime objects and fold plan unchanged. Preserve both measured
configurations, compare runner tests against matching assembler reference;
no compiler or assembler workaround and no production flag change.
All24 paired DXRCHECK PASS. All16 explicit/folded reference tests
on PDP-6/KA10 PASS and images byte-identical to runner reference.
Additional14 words per multilib demonstrated relative to V62 double-only
fixture's folding gain, not directly comparable absolute image sizes.
No timing/peak RAM or full application qualification. No new verifier
or Policy. Archive-aware production folding remains deferred.

Evidence daimos-tools/research/p10super-p10fold-20261211-v63/:
selected member lists, plans, reports, 24 image measurements, input
hashes, initial and final test logs, SQLite snapshot
 dsh-functions-super-fold-v63.sqlite3 (integrity ok).
Testkit tests/experiments/daimos-p10fold-libgcc-convert-20261211-v63.c
and daimos-p10fold-multilib-20261211-v63.sh (reuses V61 double test).
No production changes, installation, merge or DSH guest work.
