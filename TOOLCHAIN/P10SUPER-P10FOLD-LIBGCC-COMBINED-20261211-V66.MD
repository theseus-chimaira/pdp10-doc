# Combined Libgcc compaction and fold-aware comparison V66

2026-12-11. Research only; production integration deferred. Combine
V63 conversion/arithmetic fixture, V64 Type166 and SF fixtures, and
V65 conversion fixture as separate translation units with renamed
entry points. V63 nested include requires renaming its outer main
in a temporary source copy. New test main calls all four tests with
separate failure-code ranges. Compile same source/flags per ABI;
reference and candidate use identical fixture roots and archive
extraction order. V65 recorded inputs unchanged. Reuse V64/V65 exact
replacement members; nine native71/eight raw72 changes. Reference
explicit-member image and map reproduce ordinary archive link exactly.

## Paired DXR results (decimal 36-bit words)

| Variant | Native71 | Raw72 |
| --- | ---: | ---: |
| Reference plain |1904|1773|
| Reference fold |1872|1741|
| V64/V65 plain |1889|1760|
| V64/V65 fold |1859|1730|
| Fold-aware plain |1889|1760|
| Fold-aware fold |1857|1728|

BSS553 for all variants; no added JRST. All20 DXRCHECK PASS
(archive + three variants with plain/greedy/exact links, per ABI).
Six exact selections complete, scores match greedy. P10SUPER
reordering/peephole score zero for all six member sets.

V65 cmpdf2 changed terminal equal-result SETZ/POPJ into a greater
return tail, losing a two-word zero-cost fold. New fold-aware source
keeps the original low-word comparison and result-tail layout;
replace the five-word high comparison with CAMLE/JRST greater,
CAMGE/JRST less. Equal high words fall through to low comparison.
Object remains14 TEXT words, one fewer than installed reference.
Restores full32-word folding potential (previous combined30) with
no new admission rule, plan format or verifier. This is a concrete
case where equal-size local alternatives differ in final link size.
Final paired gain47 native71/45 raw72, exactly the sum of separately
measured changes and restored folding, only for this fixture.
No claim that execution costs of all comparison paths are unchanged.

Native24/24 PASS, reference/V64-V65/fold-aware, plain/folded on
PDP-6 and KA10 for both ABIs; each tested DXR compared byte-exactly
to paired link. Exact-selector images checked structurally, not
separate simulator executions. All previous focused arithmetic
witnesses run; not exhaustive arithmetic/flag or timing qualification.
Base multilib combination not tested. No production changes, archive
installation, automatic P10SUPER transformation, Policy changes,
merge or DSH guest work.

Research daimos-tools/research/p10super-p10fold-20261211-v66/:
fold-aware source patches, member lists, plans, exact groups, super
reports, image/selection/input hashes, native logs, SQLite
 dsh-functions-super-fold-v66.sqlite3 (integrity ok).
Testkit tests/experiments/daimos-p10super-libgcc-combined-20261211-v66.c
and .sh, existing V63/V64/V65 fixtures reused.
