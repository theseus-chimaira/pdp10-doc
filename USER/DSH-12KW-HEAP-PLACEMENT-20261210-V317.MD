# DSH measured 12KW heap placement V317

Private C-only V316 experiment. Reuse V243 lower and best-fit
placement rules with current contiguous reserve and nested argv
arena. No new native ASM, resource limits, stack reserve, kernel,
toolchain changes or production integration.

First-fit lower split leaves a free suffix for in-place growth.
Image10592 (+5 vs V316), TEXT9506/DATA1086/BSS656, reserve440,
reclaimed1080, initial12288. Both V245 cases11 PASS, raw BRK12288,
external live0, actual mapped VM12288, SP12204,853 stable allocator
returns, minimum lower free13, zero invalid observer diagnostics.
V316 needed53 external words despite71 lower free words in3 holes.
V317 reaches the 12KW target for both measured maximum-pressure
fixtures. Observed stack margin84, not a proof of maximum depth.

Existing V276 occupancy model with V243 lower placement and anchor
adaptation passes SIMH/AAP:640 mixed operations plus boundary,
refusal and reclaim checks. Model external peak220 and69 refusals
on both backends, not whole-shell observations. Testkit adapter:
tests/experiments/daimos-dsh-reserve-lower-model-test-20261210-v317.sh.
Independent exact replay SHA256
687907879bd347b3b2cd5b882a3e795747a4db9980edd859e0f4f3ab741822c0.

Profile44 PASS then bg-source-wait-06 timeout, observed BRK/VM12288,
live0/SP11990,658 allocator returns, no invalid diagnostics.
Historical WAIT timeouts occurred in other builds; cause unresolved.
Bestlower image10601 (+14), reserve431, observer binding failed;
bestupper image10597 (+10), reserve435, size-only. Neither has a
native workload result; no correctness rejection inferred.

Measured target achieved, release acceptance withheld. Existing
Policy coverage must be established for startup DATA reachability
and mutable private image swap behavior; full stack depth, refusal,
standard/KCC/overlay, physical and release tests remain open. No
new verifier, install or merge. V303 source c6bb078f unchanged.
Research sources, scripts, TSV and SQLite in
daimos-tools/research/p10super-v317/.
Evidence HOME/tmp/dsh-placement-20261210-v317.1e0smm and
HOME/tmp/dsh-reserve-lower-model-v317.xMApOD.
