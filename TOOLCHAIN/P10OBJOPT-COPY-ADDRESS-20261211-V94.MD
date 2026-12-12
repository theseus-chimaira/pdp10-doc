# P10OBJOPT reviewed address and copy alternatives V94

2026-12-11. Review R002/R025 copy chains and R010 address calculations
in the selected V93 DSH source. No generic liveness/admission rule.
Many copies preserve a live value, e.g. both DIVI dividend registers,
multiple call arguments and callee-saved pointers. The dsh_flow_pending
leaf's input pointer and skip chain do not permit the proposed simple
copy elimination. Retain the original leaf. General MOVE/ADDI -> MOVEI
is not valid without proving the full 36-bit value fits the 18-bit EA
and arithmetic flag requirements. Two exact ordinary-C sites selected.

Stack-address site: MOVEI011,0777743(017); MOVE1,011; ADDI1,1 becomes
MOVEI011,0777743(017); MOVEI1,0777744(017). Both are adjacent valid
words in the existing stack frame; AC11 preserved. No general address
wrap claim. Following SUBI3,1 is unchanged. Script parsing site:
MOVEI4,020; MOVE2,4; SUB2,013 becomes MOVEI2,020; SUB2,013, with AC4
not read before its overwrite at L1998. Existing control flow unchanged.
Original execution object reassembled byte-exact. Four combinations
scored and linked:10266/10265/10265/10264, BSS933/fold41 unchanged.
Reference DXR/map byte-identical to V93. All four DXRCHECK/startup
adjacency checks PASS. Unique minimum applies both changes. SHA256
cf603ed68d9e3624beba4f1bbeb378165aee324d8e365f4ebfdc2f4aa7d6d60c.
Two instruction words eliminated without adding branches or helpers.
Frozen V363 96K GCC guest profile56/56 PASS, orderly halt; PS12288
logical words, not high-water or timing measurement. No direct site
coverage, depth/swap/peak regression or production qualification.
25 image words remain to get strictly below10240. No KCORE/MRES
changes, new Policy, production install or generic verifier.
All8204 prior input hashes verified. Research p10super-p10fold-
20261211-v94 contains source patch, reviews, alternatives, selected
plans, guest logs and cumulative SQLite. Existing testkit reused.
