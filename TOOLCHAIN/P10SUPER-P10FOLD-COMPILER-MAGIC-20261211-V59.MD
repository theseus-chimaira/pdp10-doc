# Compiler matrix and native constant signatures V59

2026-12-11. Research only; production integration deferred. V58
one-JRST candidates remain report-only. No approved cold list or new
plan format. GCC3.2 generic crossjumping is intrafunction; target
prologue/epilogue expansion does not provide a shared epilogue outliner.
No compiler changes. Existing -Os enables crossjumping. 17 configurations
on each of V56 selected DLINK and V53 active DOBJ reuse, 34 builds OK.
DLINK reference2827, without crossjumping2879; DOBJ reference987,
without crossjumping1038, without GCSE981. All other tested DLINK
options are no smaller than -Os. Do not select no-GCSE as a production
workaround; its six-word saving is an unqualified local finding.
Reference DLINK object matches V56; DOBJ current compiler reference
987 vs historical V53 992; current DARC/OBJDUMP also rebuilt. Count
only paired current-build differences. No new compiler installation.

## Source changes

Common experimental nd-magic-v59.h macro encodes six fixed ASCII
characters into SIXBIT at compile time. Replace only known valid
DOBJ1/DOBJ3/DARC1/DXR2/TX2 string constants in current candidates.
Keep generic nd_magic and public ABI. DOBJ constant signatures987->972;
nd_read_exact remaining-count/pointer loop987->982, combined967.
Preserve zero-length and valid positive partial-read contract, error
return for nonpositive reads. A positive read at least the remaining
count finishes the loop. No new I/O bounds or malformed record rules.
DLINK2827->2798; DARC456->453. No DATA/BSS growth. Macro header shared.

## Paired DXR results (decimal 36-bit words)

| Program | Reference no fold | Candidate no fold | Reference min1 | Candidate min1 | BSS |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| DARC |2239|2216|2231|2208|557|
| DLINK |5429|5380|5418|5369|73|
| OBJDUMP |2718|2698|2710|2690|45|

All12 DXRCHECK PASS. Same library inputs and V49 zero-cost folding;
new plans generated for new object offsets. No additional retained
JRSTs, gains23/49/20 attributable to source changes, not compiler or
fold count changes. No full guest tool invocation or timing claim.

## Qualification

Existing testkit V53 DOBJ1/3/name fixture recompiled and linked against
actual V59 reference/combined DOBJ assembly, PDP-6/KA10 4/4 PASS.
Existing V56 linker relocation/writer fixture reused unchanged,
reference/selected current sources with V59 combined DOBJ, 4/4 PASS.
Includes DXR output header, 672 halfword cases, WORD36, 512 opcode
classification comparisons and name/error cases from those fixtures.
New targeted partial-read/archive fixture creation was blocked by the
execution environment; those additional cases were not run. DARC
writer full native execution not qualified. No new testkit files.

Research daimos-tools/research/p10super-p10fold-20261211-v59/:
flags, source patches/shared header, object and image hashes, input
lists and fold plans, regression log and SQLite versioned snapshot
(dsh-functions-super-fold-v59.sqlite3, integrity ok). No production
changes, install, merge or DSH guest work.
