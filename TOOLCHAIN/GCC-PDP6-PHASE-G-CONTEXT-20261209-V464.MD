# PDP-6 GCC Phase G current static and dynamic contexts V464

System compiler remains v429, source commit
f268c7a277750d5d088bd3b58afc1484a530913b. Installed cc1 SHA256
a29a058cd279d1f4922ec9b9fb6bfb11fcd248238c0552dcaebc0ed65bf6656f.
All GCC deployment files and replay tools match V444. KCC remains
outside this GCC-only replay.

V458: replay the 86 original V309 strict, tail and focused profiles,
checking the frozen V334 input identities, recognition markers,
printer sequences, seed assembly and available encoded objects.
82 exact profiles; four old integer profiles fail precisely at
retired positive-DIV register/memory operands (code 187).
V460 supersedes these four profiles: 540 surviving sequences and
selected lengths identical, 24 retired cases rejected by actual
recognition. Original literal alternative 2 is current alternative 1.
V441 already covers current constant alternatives 0 and 1.
40408 successful profile records including 556 forced printer cases
for four previously guarded-out patterns; forced cases are excluded
from current-path evidence. No new compiler defect.

V459: 48 dynamic profiles, 5104 accepted observations, 80 expected
rejections, all exactly matching the historical markers and sequences.
V461 reconstructs all 68 historical guest sources from current
printer sequences and the original result oracles, then reassembles
and independently relinks exact images/maps. 136 retained model
outcomes, 4164 positive checks, 28 expected negative outcomes.

V462: extend actual execution to all 174 accepted byte-memory
contexts in each of four CPU/ABI profiles. Exercise both volatility
states, register ties, indirect/slot pointers, preincrement and
constant 9-bit fields. Use existing independent V277 full-register
and surrounding-memory result oracle, selected data endpoints.
696 operand contexts, 128 positive guest groups and 16 negative
groups. 288 fresh model outcomes, 13056 positive checks and 32
expected negative outcomes. All pass. The 64 rejected byte-memory
contexts are not executed. No general arbitrary-pointer or
ordered-request proof is inferred from result identity.

V463: preserve all 508 original obligations. All 450 original
static paths have an explicit current disposition: 440 bounded
observations, four retired guards, five source-only dispositions,
one retired DIV alternative. The 34 previously natural-only paths
are present in the current V448/V432 final annotations. V432 adds
39761 resolved lowering annotations for the current join.
4432 explicit dynamic printer contexts across 34 code/alternative
pairs have exact inline length and emitted sequence evidence;
672 elision contexts and 80 rejections recorded separately.
844 printer contexts have positive guest-oracle membership
(696 byte memory, 84 native register, 42 stack, 22 signed HI).
21 dynamic obligations have strict context records; 13 have direct
guest context records. This is bounded evidence, not final
per-context semantic/request/timing qualification.

All source and tool identities, current report and selected artifact
hashes checked. Testkit ownership 1481 scripts, zero issues.
No production source/installation change. No new full PDP-6 sweep.
Remaining: rebind other historical semantic guest families, precise
per-context cost and ordered-request coverage, G6/G7 acceptance.
No KA10 integration yet.

Manifest PDP6-GCC-PHASE-G-CONTEXT-20261209-V464.json
SHA256 3cd5a60aebd7d71a271100bbd7c9651a490882ed87e726ccc14bdfc931d6e8c2.
Evidence HOME/tmp/gcc-phase-g-context-v458.HFT14K6q.
