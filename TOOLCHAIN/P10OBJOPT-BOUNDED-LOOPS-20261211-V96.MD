# P10OBJOPT bounded loops V96

2026-12-11. Continue V95 reviewed ordinary-C source alternatives, no
new verifier, admission rule or Policy. Retired 10 KW DSH TEXT target
remains retired; separate peak logical VM <=12288 remains unchanged.
Three coherent transformations in the execution object: dsh_name_valid
retains full-width rejection of zero, negative-as-signed and >64 length,
then removes redundant zero and unsigned comparisons in its read-only
name scan; READ validates 2<=argc<=24 at entry and preserves argc in
AC15 across native71 calls, so both name validation and assignment loops
use that bound directly. Remove unnecessary biased bound store; preserve
all frame geometry, input checks, call order and live registers.
Manual source review, exact original reassembly, eight combinations
scored and three actual links. Image10257->10240, BSS933, fold41.
Individual linked-score gains6/5/6; all three selected, no added
helper, jumps or storage. Reference DXR/map byte-identical to V95;
DXRCHECK/layout3/3 PASS. Candidate SHA256
3557a915f8d76cfb9276016c5f07d6b1d5154c0ddd8f0e7cac6382346edafa6b.

Expanded existing frozen V363 guest profile with four READ probes,
including multi-variable assignment, invalid name and missing name.
Testkit fixture daimos-p10objopt-bounded-loops-20261211-v96.probes.
Both V95 and V96 full runs59/60 PASS: all original56 pass, and the
same new v96-read-multiple test fails with identical DSH: NOT FOUND:
V96R output following the function-definition command. Both isolated
runs9/9 PASS including correct three-variable splitting. Thus the
extended-profile failure is demonstrably shared by the reference;
its cause (function-definition/resource-state issue) is not established.
Do not treat the full profile as passing, weaken its expectation or
claim production qualification. V96 remains an experimental candidate;
V95 remains last reference accepted against the original profile.
Isolated PS12288 logical words, not peak. No measured timing, depth,
swap or high-water qualification. KCORE unchanged, MRES secondary.
Common sequence extraction not attempted in this iteration. No new
Policy, production install or merge. All8331 V95 hashes verified.
Research p10super-p10fold-20261211-v96 contains reviewed source,
patch, plans, all four guest logs, matching failure outputs, database.
