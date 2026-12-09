# PDP-6 GCC Phase G measured corpus cost ledger v366

2026-12-08. Frozen clean v361 compiler, compare all 924 natural C
configurations with v348 installed reference. Check exact image/map
and both model logs, decode resident TEXT/DATA/BSS from actual DXR
headers, obtain AAP step counts from verified result logs. No new
guest execution or target changes. Initial serialization failed
because an archive-size list shadowed the argument object; corrected
and reran all checks. No target defect.

| Optimization | Resident word delta | AAP step delta |
|---|---:|---:|
| O0 | -9262 | -552244 |
| O1 | -2784 | -204766 |
| O2 | -4220 | -389049 |
| Os | -3402 | -246716 |
| Total | -19668 | -1392775 |

Totals: 3466813 -> 3447145 resident words; 194506488 -> 193113713
steps. 588 smaller, zero larger; 572 fewer steps, 16 more. All
16 slower profiles also save RAM: aggregate -220 words, +35940
steps, three packed fixture families. Record every row separately.
RAM-first preference favors these tradeoffs but does not automatically
constitute G6 acceptance. Step counts are not elapsed runtime or
complete nominal IT0 timing. Corpus sums are not one application.

Eight corrected heap/stdio archives save 196 words against corrected
v322, but are 482 words larger than historical installed archives.
Do not confuse those two baselines. Deployment and full cost/context
acceptance remain open. No classification or installation changes.

Manifest PDP6-GCC-PHASE-G-CORPUS-COST-20261208-V366.json.
SHA256 eef4b8ba1532b3774b495be7cf8e3ea0584d70e7451855a2324a3099163a71a4.
Evidence HOME/tmp/gcc-phase-g-clean-v361.qpFFtRxa/cost-v366.json.
