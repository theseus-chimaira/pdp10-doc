# P10SUPER and P10FOLD V36: relocation-span search

Date: 2026-12-11. Experimental host optimizer; not installed.

## Exact-match discovery

A short prefix of two otherwise identical relocatable blocks can fail
comparison when a corresponding local forward target is outside the
prefix. A longer span that includes both targets can match. Prefix
failure therefore cannot terminate the search in general.

V36 computes the feasible length interval of each pair of halfwords.
For relative internal targets the lower bound is the target offset plus
one. Equal absolute targets in the same object must stay external, which
places an upper bound on the length. Other relocation constraints are
unchanged. The longest feasible exact span is used in both search modes;
left-dominance uses the actual span length, and cross-domain subranges
are checked with the existing range equality predicate. DLINK's
validation rules are unchanged. Extra working storage per comparison
is constant.

## Measurements

All quantities are decimal 36-bit words unless noted otherwise.
The 25-object older DSH corpus was relinked in identical fixed order,
with the same runtime archive and minimum span 2. Image 18601 -> 18555,
BSS 234 unchanged. Both images pass DXRCHECK; no full boot test was run.
The V339 34-object DSH corpus has image 10475 (minimum 1) and 10480
(minimum 2), BSS 771, with byte-identical V35 and V36 outputs.
V339's previously recorded image was 10477; the two-word gain is
attributable to the V35 baseline, not to the V36 span correction.

The 12-word regression fixture links to 8 words and executes correctly
on simulated PDP-6 and KA10. A deliberately truncated invalid plan is
rejected. Strict C99 warning-free host build and V1277 fold-plan field
regression pass. The expanded search has a modest host CPU cost in
spot measurements; no general speedup is claimed.

A census of 27 existing build groups identified additional selected
fold words in command (+26), old DSH (+46), utility-member-doc (+25),
utility-member-misc (+97), and utility-member-text (+91). Only the DSH
result was confirmed by actual linking; separate program/archive groups
are not a single resident image and these figures must not be summed.

P10SUPER V294 peephole-only census: 390 existing build objects plus
34 V339 DSH and 21 historical KCORE objects, 445 corpus rows including
overlapping versions, 121294 TEXT words. Six REWRITE and four guarded
sum reports remain advisory, with no new rewrite admitted or applied.
Full scheduling census is not complete. The research-only exact donor
selector completed for V339 DSH and the 21-object KCORE subset, at
minimum lengths 1 and 2, without improving the greedy selected word
counts (45/40 and 55/40 respectively). It is not integrated.

## Research records

`daimos-tools/research/p10super-p10fold-20261211-v36/` contains the
patch against V35 snapshot 782929b1, the exact-selector experiment,
collection script, object hashes, reports and a versioned SQLite
backup of the V339 research database with six additional V36 tables.
SQLite integrity_check: ok. The production tree and installed tools
remain unchanged. Regression script:
`daimos-testkit/tests/validation/daimos-p10fold-span-v20261211_36.sh`.
