# P10OBJOPT immediate comparisons V93

2026-12-11. Continue V92 DSH ordinary-C source review, no new
admission, generic liveness verifier, or Policy change. Remaining five
R023 sites manually reviewed in exact V92 objects: lexer L61, expansion
L47, execution L1554/L1738/L1876. Replace MOVEI6,k followed by CAME/CAMN
with CAIE/CAIN, preserving both comparison successors and existing
TDZA boolean idiom. AC6 is volatile and not a live input at the reviewed
continuations under the existing closed ordinary-C contract. Reassemble
all three original source objects exactly before constructing variants.
Three source slots have2/2/8 choices; existing joint scorer evaluates
all32 combinations. All retain41 folding words; unique minimum applies
all5 changes. Local words saved5, no additional jumps or helpers.
Reference/all/selected actual links10271/10266/10266, BSS933 unchanged.
DXRCHECK and startup adjacency3/3 PASS, reference DXR/map exact V92,
selected/all image SHA256
f62e8602472cc62429f04a068dc19213c5b5119d2b9f69f93511c7cb066a4e39.
Frozen V363 96K GCC guest profile56/56 PASS, orderly halt; PS12288
logical words, not high-water measurement. No direct site coverage
measurement, depth/swap regression or production qualification.
Together V92/V93 review and apply all7 R023 occurrences from V92 DSH
census; no generic immediate rewrite of arbitrary assembler.
Copy chains remain open: e.g. 17-literal-v72 MOVE4,3/MOVE5,4 supplies
both registers of a subsequent DIVI, so the first destination is live.
Do not infer redundancy from a syntactic copy chain. No copy-chain
transformation applied. KCORE remains mature reference, native tools
unchanged, MRES secondary. No production install. Research directory
p10super-p10fold-20261211-v93 contains review, generator, exact source
patch, scores, link/guest logs and cumulative SQLite. All8141 prior
V92 hashes verified. Existing testkit guest harness reused.
