# KCC freestanding C99 conformance plan and first implementation

Date: 2026-12-01. Target: ISO/IEC 9899:1999 with TC1-TC3, nine-bit
C characters, native PDP-6/KA10/KI10/KS10 and supported portable
profiles. This is a new conformance goal, not a claim that KCC already
conforms. It supersedes the June C99-LITE roadmap as current policy.

## Scope and resource contract

C99 section 4 paragraph 6 exempts freestanding implementations from
complex types and requires the seven headers float.h, iso646.h,
limits.h, stdarg.h, stdbool.h, stddef.h and stdint.h. The remaining
language requirements still apply. Hosted libraries, Annex F IEC 60559
floating point and Annex G complex arithmetic are separate targets.
See WG14 N1256 (https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1256.pdf),
sections 4, 5.1.1, 5.2.4, 6 and 7.18; DR 248 clarifies the optional
freestanding sig_atomic_t/wint_t limits
(https://www.open-std.org/jtc1/sc22/wg14/www/docs/dr_248.htm).

Do not implement complex types, GNU nested functions/trampolines,
zero-length arrays/empty structures, GNU block-local labels, GNU
variable-length structure members, initialized flexible array members,
GNU machine modes or GNU89 inline rules merely for ISO C99. Weak/alias
linkage, GNU extended assembler and over-alignment remain optional,
separately justified extensions. No IEEE representation assumptions.
The legacy seven-bit character mode is not C99-conforming; the target
for this plan is the standard nine-bit ABI.

RAM first, speed second, disk size third. Preserve streaming compiler
phases and the existing 64K target. KPARSE/KGEN remain over the 56K
static target; do not retain full translation units or grow unbounded
symbol, token, tree or macro buffers. Measure image+BSS before/after
and eventually native peak heap/stack/buffers for every increment.

## Unsupported-cell audit (v66h baseline)

The 22 legal KCC profiles contain 2,008 explicitly unsupported cells
across 103 sources (excluding invalid PDP-6 generic-PDP-10 profiles).
The v60u exclusion manifest covers 54 sources and 1,154 cells:

| Category | Cells |
| --- | ---: |
| Nested functions/trampolines | 220 |
| Complex arithmetic (including GNU-only forms) | 154 |
| Empty structures/zero arrays | 154 |
| Extended GNU asm | 154 |
| Block-local labels | 134 |
| Weak/alias linkage | 88 |
| Variable-length structure members | 74 |
| GNU machine modes | 66 |
| Over-aligned typedefs | 66 |
| GNU89 extern inline | 22 |
| Initialized flexible member | 22 |
| Other processor, scope, historical exclusions | 854 |

Do not equate unsupported with pass or purge active obligations.
Eighteen PDP-6-only regression sources have 360 other unsupported
cells; revalidate independently before reactivation, especially
ordinary arithmetic, bitfields, strings, wide multiplication/shifts,
union operations and integer conversion. CPU-specific DEC floating
representations and compiler-specific builtins need their own oracles.
Other fully excluded examples include portable short-bitfield array
writeback (22 cells), worth an independent replay. Preserve GCC
registrations and the frozen historical failure evidence. The separate
stale-test purge and target-oracle handover are still pending.

## Strict-mode probes and work order

Independent v66h -Pc99 compile probes accepted _Bool, restrict,
variadic macros, designated initializers, file and block compound
literals, flexible members, VLAs, hex floating literals, wide UCN
literals and trigraphs. Acceptance is not complete semantic validation.
Concrete failures: digraphs, _Pragma (including macro expansion),
array parameter static/qualifiers/[*], UCN identifiers, narrow UCN
literals, va_list multiple declarations, and missing required headers.
Plain external inline and extern inline both emitted external bodies;
ISO C99 6.7.4 requires distinct linkage/emission rules and constraints.

P0: complete mandatory headers/predefined macros, run strict header
and ABI tests, review portable unsupported profiles. P1: digraphs in
preprocessing and tokenization (including %: and %:%:); _Pragma using
existing pragma machinery after macro expansion; C99 array parameter
qualifiers/static bounds and prototype [*]; correct ISO inline linkage
across translation units without storing whole source. GNU89 inline
remains a separate non-goal. P2: UCN identifier spelling/normalization,
source and execution character mapping (including narrow literals),
translation limits from 5.2.4.1, additional semantic/constraint tests,
strict C99 all-profile coverage and multitu linking. Retain ASCII source
files; universal character escapes can be written entirely in ASCII.
Native guest execution and measured peak memory remain acceptance
requirements, not inferred from hosted cross compilation. No hosted
C99 or full C99 compliance claim until the relevant gates pass.

## v66i header increment

KCC 3adb42c, pdp10-testkit b7f41e38.

- Add stdbool.h, iso646.h and stdint.h. Integer least widths are 9,
  18, 36 and 71 bits; fast widths are 36/36/36/71 bits. Signed and
  unsigned intmax_t/uintmax_t use the 71-bit arithmetic representation
  occupying two words. Do not define false exact-width 8/16/32/64 types.
  Pointer-sized integer types are one word and tested for void-pointer
  round trips. WCHAR limits follow signed int. Do not invent optional
  hosted sig_atomic_t/wint_t types. C99 constant macros use promoted
  types for narrow integers and correct wide suffixes.
- Complete target limits.h, including unsigned plain char, signed and
  unsigned narrow limits, long long limits and single-byte execution
  locale MB_LEN_MAX. CHAR_BIT follows the compiler's __CHAR_BIT__;
  stdint.h rejects the legacy seven-bit mode. Full multibyte support
  remains open. Existing float.h is unchanged; independently verify its
  numerical values and CPU-specific floating-point behavior.
- Replace size_t, ptrdiff_t and va_list type macros with typedefs;
  preserve the native variadic stack-slot rounding and va_end argument
  evaluation rules. Reserved internal _KCC_offsetof is recognized in
  ANSI modes, not just extension modes. This fixes strict header use.
- Define __STDC_HOSTED__ = 0 for the target in ANSI modes. Existing
  __STDC_VERSION__ = 199901L selects the C99 dialect; it is not evidence
  of conformance. Header/compiler versions must be installed together.

Validation: strict C99 header runtime test 22/22, two existing variadic
matrix sources 44/44, offsetof 72 rejection checks and 16 split-pipeline
executions. Existing va_end/variadic companion replay 18/18; historical
va_end archive audit preserves its original SHA and accepts only the
reviewed v61j slot rounding and v66i typedef transition. Policy
282/282, 60 contracts and 673 negative controls; full phase identity
gate including the strict header fixture passes; inventory zero errors.
Native DXRs all validate, image+BSS in words:
KCC/KCPP 35480 (+33 each), KPARSE 63086 (unchanged), KGEN 60764
(unchanged), KOPT 29881 (unchanged). All 15 existing native build
warnings remain; no new warning count. Staged installation 73 files,
byte-identical to the tested private prefix. No shared install or
native guest execution claim. Compiler and testkit candidates were
built in isolated worktrees, preserving the separate dirty test purge
and ongoing GCC work.

Evidence: $HOME/tmp/kcc-c99-audit-20261201-v1.HZBZ0q and
$HOME/tmp/kcc-c99-headers-v66i-20261201-v1.Ln4a2y.

## Portable unsupported scope replay (v66i)

Testkit 3ed57f7b; unchanged KCC 3adb42c. All 18 previously PDP-6-only
regression sources, the fully excluded short-bitfield array test and
two GCC-only conversion stage wrappers were replayed. 442 cells:
416 pass, 24 link_fail and two run_fail; all 36 prior active controls
passed. Re-enable only complete optimization pairs (matrix columns).
Exactly 189 original KCC columns/378 cells now execute their unchanged
assertions. All original sources and all GCC matrix fields unchanged.

The 24 conversion wrapper failures are invalid KCC registrations:
conversion.c hides the called stage functions behind #if __GNUC__.
Retain those original wrappers for GCC and their KCC exclusions; do not
fake GNU predefined macros. ISO long-long conversion verification
remains a separate valid requirement.

The two KI10/KS10 unoptimized pdp10-dec-double-signbit-v1.c failures
are explained by DMOVN clearing the unused low-word bit 0. Optimized
literal encodings happen to copy the high-word sign there. DEC's
1982 Processor Reference, section 1.4 (floating point numbers) and
2.2 (DMOVN), distinguishes the fixed-point sign copy from floating
point's ignored operand bit and zero result bit:
https://bitsavers.trailing-edge.com/pdf/dec/pdp10/1982_ProcRefMan.pdf
The software D-format sign-copy oracle is retained on all 18 software
profiles; native KI10/KS10 (four cells including the two optimized
passes) keep its exclusion. The new native-only
kcc-native-df-negation-v66j.c tests all 71 value bits, a low-fraction
borrow, negative/positive round trips, zero and both ignored operand
bit encodings. Four cells pass. No compiler or simulator change.

KCC unsupported census 2008 -> 1630; active 43108 -> 43490 (+382).
Inventory passes with zero errors. Exact 410-row evidence manifest:
PDP10-KCC-PORTABLE-SCOPE-REPLAY-20261201-v66i.tsv in pdp10-testkit.
Original 406 excluded cells and four new tests retain observed statuses
and source hashes, not fabricated passes. Evidence directory:
$HOME/tmp/kcc-portable-scope-v66i-20261201-v1.mkH42O.
No new compiler defect proven, no new full sweep, and no new native
memory measurements (compiler unchanged). Next: further portable
scope review and the digraphs implementation; retain nonportable ISA
and explicitly excluded GNU features. The stale-test purge remains
separate, and shared KCC is still v66g.

## v66j digraphs and macro rescan increment

KCC 63553a1; pdp10-testkit 737a58e1. C99 6.4.6 alternative punctuators
<: :> <% %> %: %:%: are implemented in the raw preprocessor lexer.
Keep their original token spelling until macro expansion is complete;
stringization and token pasting operate on spelling, not canonical
punctuation. Both directive scanning paths (including skipped groups
and text -E output) recognize %:. Maximal munch handles %:%: and
restores a lone trailing percent when the fourth character is not a
colon. Explicit C89 mode does not recognize digraphs; the default
legacy and GNU modes accept them, as does strict C99. Literals and
comments are not reinterpreted. No persistent token fields added.
Append PP-only token numbers without changing existing token/node IDs;
normalize before emitting cooked KPT tokens. The split parser, backend
and optimizer do not compile in the spelling-only token table entries.
KPT/KIR/KPCODE record formats and existing op numbers are unchanged.

The historical upstream paste2.c uncovered two independent older
macro defects. F() supplies one empty argument if F declares a
parameter, zero if it declares none. Reset argument-tail bookkeeping
between arguments. Pasted names must be rescanned with the full
active hideset, including the replacing macro; remove the obsolete
premature classification that omitted it and recursively expanded the
active macro. Initial paste2.c replay 22 compile failures, final
22 pass; no changes to that source or its assertions. No broader GNU
macro extension compliance claim.

Verification: new strict C99 digraph fixture 22/22; three unchanged
imported sources c99-digraph-1.c, digraphs.c and paste2.c admitted in
all 22 KCC profiles, passing in the runner's default mode. Final
selected preprocessor/header guard includes all 88 new cells and 162
existing cells: 250/250 pass. Registered text test covers all six
spellings, %:% lookahead, line splicing, inactive conditional groups,
preprocessed source recompilation, explicit C89 boundary and three
invalid replacement-list controls. Policy 282/282, 60 contracts and
673 negative controls. Phase gate 88/88 (strict full-pipeline byte
identity in unoptimized mode; existing optimized normalization
contract), including strict C99 fixture. Inventory and script
ownership zero errors. Active KCC cells 43490 -> 43578; GCC unchanged.

Native image+BSS words: KCC/KCPP 35622 (+142 each), KPARSE 63086,
KGEN 60764, KOPT 29881 unchanged. No BSS growth. All five DXRs validate;
15 existing native warnings unchanged. Staged 73-file installation
byte-identical to tested prefix. Hosted compiler SHA256:
5b24ba03fbfefa0d394f14544790f616febb7601864f3f0b085638a3588014b9.
Evidence: $HOME/tmp/kcc-digraph-v66j-20261201-v1.KrUQhn.
No full matrix, shared installation or native peak RAM claim.
Next implementation: _Pragma, then qualified/static array parameters.
The separate original-oracle retirement and stale-test purge remain
uncommitted; preserve the active GCC worktree.

## v66k _Pragma and shared pragma processing

KCC e4c882f, testkit abfeef0e. C99 6.10.9 _Pragma is handled at the
final macro-rescan/cooked-token boundary, not during argument prescan.
This preserves stringization and lets discarded arguments disappear
without executing their pragmas, while duplicated arguments execute
in their final positions. Macro-generated operand parentheses and
strings, pasted operator names, wide strings and ordinary direct
invocations are supported. Destringize only escaped quote/backslash;
retain all other escapes for retokenization by the existing PP lexer.
The resulting tokens are dispatched exactly as pragma contents, not
as nested preprocessing directives. Conditional skipped groups do not
execute the operator. Explicit C89 mode leaves the identifier alone.
Do not treat _Pragma within preprocessing directives as an additional
nested directive mechanism. No KPT/KIR/KPCODE record change.

The shared pragma dispatcher exposed older defects: include-once
state was cleared after leading headers had already been consumed;
move reset into ppinit. Match complete pragma names, not prefixes;
bound legacy title parsing and reject an empty request_library title.
Text preprocessing has no assembler output stream, so preserve a valid
request_library directive instead of crashing. Message diagnostics
use outmsgs, separate from normal preprocessed output. Retain a
separating space when removing an operator from text output so adjacent
punctuators cannot become a different token. The existing include-once
cache size/name-key policy remains unchanged. This increment does not
implement new STDC floating-environment or contraction behavior, or
new transport of legacy compiler-control pragmas through split phases.
Those are distinct remaining scope items, not evidence that the full
C99 conformance target has been met.

Verification: 22 strict runtime and 22 invalid-operand matrix cells
added. Final preprocessor/header guard 316/316; optimization policy
282/282, 60 contracts and 673 rejected controls; phase gate 90/90.
Registered text test checks macro side effects, deferred stringization,
unknown names, ordinary and operator include-once, text round trip,
C89 and 12 malformed-input cases. Direct and macro-generated once
also passed an independent integrated versus KCPP/KCC1 assembly
identity check. Inventory and script ownership zero issues. Existing
matrix rows byte-identical; active KCC cells 43578 -> 43622. GCC untouched.

Native image+BSS words: KCC/KCPP 35895 (+273 each); KPARSE 63086,
KGEN 60764, KOPT 29881 unchanged. No BSS increase. All five native
DXRs validate, 15 existing warnings unchanged. Staged 73-file
installation identical to tested private prefix. Hosted compiler
SHA256 670229689f8a40cc5ddb4802f161283087ba5f69512888c875d321fe1cb267d5.
Evidence: $HOME/tmp/kcc-pragma-v66k-20261201-v1.CQvCAz.
No full matrix, shared installation or native peak RAM claim.
Next: qualified/static array parameters and prototype [*]. Then ISO
inline linkage, UCN and translation-limit verification. Separate
stale-test purge and original-oracle retirement remain uncommitted.

## v66l qualified/static array parameters and prototype [*]

KCC faf1571, testkit a2e0356c. C99 6.7.5.2 and 6.7.5.3: recognize bracket
qualifiers and static only on the outermost parameter array. Adjust
const/volatile onto the parameter pointer, not the element. Restrict
remains accepted without assuming additional alias optimizations.
Static specifies the caller minimum extent; no extra runtime bounds
check or ABI storage is introduced. Evaluate variable bounds at entry
using existing VLA machinery. Preserve dynamic inner extents for stride
and sizeof; distinguish a dereferenced expression from standalone [*].
Diagnose missing or duplicate static, nonpositive constant extent,
misplaced qualifiers and prototype-only [*] in definitions.

A canonical TF_VLA_STAR array flag represents unspecified prototype
extent without executable metadata or invented size. Function signature
normalization converts runtime dimensions to prototype-only extents;
parameter symbols in definitions keep their real types and bounds.
Array compatibility allows fixed, unspecified and VLA extents with
compatible elements. A composite constant extent takes precedence;
otherwise preserve a real runtime extent and its metadata. Shared
TYPE/SYMBOL structure layouts unchanged; new flag transported in the
existing KIR field, not a new record format. Matching compiler phases
are required. The initial hosted split build exposed an allocator
availability mismatch; corrected full-evaluator variant ownership
without adding allocator code to the native helper-only KGEN.

Verification: 66 new KCC cells (one semantic, two negative sources),
88/88 focused including existing VLA entry fixture. Final guard
552/552, policy 282/282 with 60 contracts and 673 rejected controls,
phase gate 92/92. Registered host check: 11 accepted declarations,
13 constraint and two explicit C89 rejections. Inventory and script
ownership zero issues. Existing matrix rows unchanged, active KCC
43622 -> 43688, GCC untouched.

Native image+BSS words: KCC/KCPP 35895 unchanged, KPARSE 63479 (+393),
KGEN 60788 (+24), KOPT 29881 unchanged. No BSS growth. All five DXRs
validate; 15 existing warnings unchanged. Nominal KPARSE headroom to
65536 is 2057 words, excluding heap, stack and OS reservations;
64K execution is not proven. The 56K static target remains unmet.
73 staged files match the tested private prefix. Hosted SHA256:
e5eb39de9c96093d68499284afc0dd528ad3f8ee07a41140d1ef68bd1d64509c.
Evidence: $HOME/tmp/kcc-array-param-v66l-20261201-v1.9ZdrOz.
No full sweep, shared installation or native peak RAM claim.

Next: ISO C99 inline linkage (6.7.4), not an inlining optimizer.
Track all file-scope declarations, resolve external emission at TU end,
and check the restrictions on inline-only definitions. Investigate
using the existing KIR global-symbol trailer as a final linkage source
for a streaming KGEN pass. The existing hosted-only static-inline
assembly spool may be reusable for the integrated compiler. Avoid
whole-TU AST retention and new per-symbol words. Validate separate
translation units, late declarations, external providers and function
addresses in both optimizer modes. This is a proposed design, not an
implemented feature; inline implementation is deliberately deferred
until the user reviews the plan. Then UCN, translation limits and
remaining header/pragma conformance. Separate purge remains open.

## v66m ISO C99 inline linkage

KCC eb4fd62, testkit b842bdf7. C99 6.7.4: in explicit C99 and GNU99
modes, accumulate file-scope declaration provenance separately from the
existing SF_INLINE flag. Only a function defined in a translation unit
whose file-scope declarations all include inline without extern is
inline-only. Any ordinary or explicit extern file-scope declaration,
before or after the body, requires external emission. Block-scope
extern declarations do not promote the body. Internal linkage remains
unchanged. Calls and addresses use the external provider; no actual
function-body substitution is required by C99. Legacy modes, including
the existing GNU89 behavior (not a GNU89 inline-conformance claim),
retain their previous policy.

Record prohibited modifiable static-duration local definitions and
references to internal-linkage identifiers before optimization, including
unevaluated expressions and declarator VLA bounds. Diagnose only after
all file-scope declarations establish that the body is inline-only.
Const local static objects are permitted. Function-only specifier checks
cover variables, typedefs, parameters, members and type names. Empty tag
declarations with inline remain a diagnostic gap, to be fixed in the
conformance review; no blanket claim of complete C99 constraints.

The hosted integrated compiler and hosted KCC1 model reuse the existing
assembly spool and emitted-reference graph. Inline-only candidates are
never replayed; late-promoted external bodies are roots regardless of
local references. Native KPARSE emits KIRX (magic KIRX, version word 10)
for explicit C99/GNU99. KIR record layouts are unchanged. KGEN first
scans record boundaries and the final global-symbol trailer, retains
only IDs of omitted definitions and reopens the binary input (the native
bootstrap does not need random seeking). The normal graph pass still
validates discarded graphs but skips generation. The KPCODE global
trailer carries actual emitted-reference marks so discarded bodies do
not create unused link dependencies. KIR9 version 9 remains accepted
and single-pass for historical dialects. Older KGEN rejects KIRX; use
matching compiler phases. The extra sequential pass for KIRX is a
performance cost, not yet benchmarked. No whole-TU AST retention or
new per-symbol words. Optional native direct KCC1, which has no file
spool, diagnoses unresolved inline candidates; the deployed native
KPARSE/KGEN/KOPT path handles them. Native static-inline reachability
spooling is unchanged from the existing documented limitation.

Verification: 88 new matrix cells (one semantic source, three negative
sources), initial focused 154/154, final guard 706/706, policy 282/282
with 60 contracts and 673 rejected controls. Registered separate-TU test:
22/22 cross profiles, with two callers and one provider from the same
header, address identity, block-scope extern references, absent unused
provider and actual missing/duplicate-provider link failures. The
extended phase gate passes the original 92/92 identity cases and 24/24
multi-unit execution cells (hosted integrated, KCPP/KCC1 and complete
KCPP/KPARSE/KGEN/KOPT, four CPU-native profiles and two optimization
modes). Six additional single-unit executions exercise late promotion
with static data. KIRX/KIR9 header checks and two malformed KIR controls
pass. Each of four hosted paths passes 12 invalid declaration cases,
11 positive declaration forms and two dialect probes. Existing matrix
rows unchanged; KCC 43688 -> 43776, GCC untouched. Inventory and script
ownership zero issues. Compare inline behavior rather than assembly
byte order because hosted spool and native KIR decisions legitimately
emit promoted functions in different order.

Native image+BSS words: KCC/KCPP 35895 unchanged, KPARSE 63856 (+377,
BSS +1), KGEN 61063 (+275, BSS +5), KOPT 29909 (+28, BSS unchanged).
All five DXRs validate; 15 existing warnings. User explicitly deferred
size optimization for this increment. The nominal 64K headroom is not
proof of native execution; no native guest peak RAM measurement.
Staged 73 files match tested private prefix; hosted SHA256:
4cc8bacb22f5ea41e056509ba640261e461c01dcd8da81f45844f47feaec9e31.
Evidence: $HOME/tmp/kcc-inline-v66m-20261201-v1.q3jnnw.
No shared installation or full matrix sweep claim. Next language work:
UCN, then remaining translation limits, header/pragma and declaration
constraint verification. Separate stale-test purge remains open.

## Shared KCC/GCC C99 conformance gate (2026-12-01)

Testkit 97e64a1a. All new C99 language increments must have shared ISO
positive/negative fixtures with both compiler matrices enabled, plus
compiler-specific regression oracles when needed. The initial gate
contains 43 sources in 25 categories, 30 newly written and 13 reused.
Strict KCC -Pc99 and GCC -std=iso9899:1999 -pedantic-errors
-ffreestanding; compiler-installed mandatory headers, without testkit
substitute headers. KCC-specific numeric model and pragma diagnostics
remain in their existing regressions, separate from portable fixtures.
Existing historical evidence is unchanged. The inventory rejects an
inactive valid profile in the versioned shared manifest and requires
the registered real multi-unit linker/runner. 11 CPU/architecture
combinations, two KCC optimization modes and four GCC modes:
22 + 44 = 66 cells per source. Invalid PDP-6 generic-PDP-10 profiles
are not activated. 700 KCC and 1772 GCC newly active cells; active KCC
matrix now 44476. 30 new sources include selected translation limits,
not every minimum in ISO 5.2.4.1.

Focused replay: KCC 726/946 pass, 154 compile failures and 66
unexpected acceptances. GCC 1265/1892 pass, 264 compile failures,
264 unexpected acceptances, 44 ICEs, 11 link failures and 44 raw
run_fail cells. Those 44 are DAS duplicate symbol failures before
execution: long distinct internal names are truncated to the same
assembler name. Total 1991/2838 pass, 847 fail, no incomplete cells.
Separate-unit links: KCC 22/22, GCC 0/44 (duplicate global shared).
KCC positive and specific missing/duplicate provider linker checks pass.
GCC pragma ICE independently reduced to duplicated macro expansion
of _Pragma. All new portable positive/negative source fixtures were
also checked with an independent modern host C99 compiler. Generic
negative matrix results assert rejection, not the exact diagnostic.

KCC defects revealed by strict mode include address-of-array in VLA
fixtures, trigraph handling, UCN identifier and narrow literal support,
minimum internal identifier length, macro argument count, conditional
nesting and rejection of variable-length compound literals, non-pointer
restrict and empty inline tag declarations. GCC defects/gaps include
pragma ICE, ISO inline linkage and constraints, strict VLAs and [*],
missing stdint.h, integer-limit preprocessor evaluation, UCN identifiers
and Boolean bitfield constraints. Preserve failures, prioritize the DAS
collision and compiler ICE/semantic bugs; do not lower C99 expectations
or inject fake headers to produce green cells.

KCC source revision eb4fd62; private hosted compiler SHA256
4cc8bacb22f5ea41e056509ba640261e461c01dcd8da81f45844f47feaec9e31.
Installed GCC driver SHA256
 dfd4f59b9fefef9013b28eae3e6fa1b1ad3603b3fa075a01c83a285dd9104d87;
cc1 SHA256 f6c6e45aa6c4dfb4bed45649b812626b2dafaba45d6bcb70e186f454d2753513.
Exact observations in pdp10-testkit/manifests/PDP10-C99-DUAL-*-20261201-v1.tsv;
raw evidence $HOME/tmp/c99-dual-compiler-20261201-v1.wPCEM0.
Inventory and script ownership pass. Neither compiler nor DAS sources
modified. No full matrix replay, native execution or shared installation
claim. Continue with compiler/assembler correctness before size work.

## DAS identifier collision repair

DAS 0be5de8 and testkit 1e4818d5 preserve 63-character names through DASIR3.
44 GCC identifier assembly failures now pass; 22 KCC compilation
failures remain. The 44 original/replay assembly files are byte-identical.
See DAS-LONG-IDENTIFIERS.MD#symbol-length-repair-and-qualification for evidence, native budget
failures and the staged installation boundary.

## v66n 63-character identifier identity

KCC 3ff06bb, testkit ef0b8924, repaired DAS 0be5de8. C99's 63-character
internal/macro minimum now supported, and external names through 63
characters are preserved for GAS/DOBJ. Expand IDENTSIZE from 32 to 64
including NUL in integrated parser and KCPP symbols. Strict C99/GNU99
reports identifiers exceeding the implementation limit; historical
modes retain their truncation diagnostic beyond that limit. No claim
of UCN decoding or arbitrary identifier length. Legacy six-character
assembler mapping is unchanged. For 63-character file-scope static
names the ordinary '$' prefix would exceed DAS/DOBJ's name limit.
Assign a module-local serial to Smaplab at first internal declaration;
emit $$I followed by the serial in octal, disjoint from ordinary
prefixed C identifiers and numeric %L labels. Same alias may occur
in separate objects, where it is local. Source spelling and __func__
remain intact. KIR graph records already transport Smaplab; KPCODED
v28 appends it to the full-length internal symbol record. No public
object-format or external-name mangling change.

KIRL v11 (legacy dialects), KIRM v12 (ISO inline prepass). Short symbol
records stay at 54 words and global records at 44; long records have
86 and 76 words respectively. New readers accept legacy KIR9/KIRX
short records only; actual v66m short streams replay byte-identically.
Old readers reject new headers. Reject unterminated KIR names and
long records under old headers; KPCODED v27 short streams accepted.
The extra source symbol storage is eight target words per allocation;
compact name storage and peak RAM reduction are deferred as requested.

Verification: original identifier limit KCC 22/22 (22 former compile
failures fixed) and GCC 44/44; new namespace source KCC 22/22, GCC
44/44. Real separate-unit identity links KCC 22/22 and GCC 44/44:
63-character external names differing in final character, same local
static spelling in two separate objects, distinct function addresses.
Phase identity 96/96, prior inline 24/24 and identifier linkage 24/24
through hosted integrated/core/full variants. Strict overlength diagnostic,
three malformed/legacy-long stream controls and actual old binary
producer/consumer compatibility checks pass. Existing symbol ABI test
updated to assert full spelling instead of obsolete truncation. No
GCC implementation modification. Shared strict C99 manifest v2 has
44 sources, 2904 cells, v1 remains historical. +22 KCC/+44 GCC cells;
all previous matrix rows preserved in the increment. Result manifests
PDP10-C99-IDENTIFIERS-20261201-v66n.tsv and
PDP10-C99-IDENTIFIER-LINKAGE-20261201-v66n.tsv. Replay fingerprints:
KCC 3bf86c21b13e8d55c257e2545a7347e973c6af689137f1bd33275c389ecd333a;
GCC driver b0c163097119684db4c7b45729d9f164f11f3f7dbc48248830fcbb8399070c4a;
cc1 9bb2df806dcd3961eb7d470a4a3d315ef2cb2a5a59bd98efdfad9b171f0ce0c5.
Guard 728/750 after exact retry of one missing-GCC executable failure
caused by concurrent installation; the only remaining 22 are the
already recorded strict base_vla.c compilation failures. Raw guard
727 pass/22 compile_fail/1 infrastructure run_fail retained. Private
GCC driver pinned for subsequent KCC p10run checks. Policy 282/282,
60 contracts and 673 rejected controls. Concurrent GCC changes merged
without overwriting; inventory and ownership clean.

Native image+BSS decimal words (previous v66m -> v66n): KCC/KCPP
35895 -> 35922 (+27), KPARSE 63856 -> 63919 (+63), KGEN 61063 ->
61197 (+134), KOPT 29909 -> 30016 (+107). BSS deltas respectively
+8, +1, +25, +16; all five DXRs validate. Static 64K headroom is not
peak heap/stack proof. Native execution and size work remain open.
73 staged files match tested private prefix, no shared installation
while GCC work proceeds. Raw local evidence:
$HOME/tmp/kcc-identifiers-v66n-20261201-v1.zAC7FX.
Next repair: strict address-of-array in base_vla.c, trigraphs and
missing C99 constraint diagnoses, then remaining feature/limit work.

## v66o strict address-of-array and function repair

KCC 0a01b21, testkit 51fa7145. The strict portability level was absent from
addrapply's standard switch, so strict C89/C99 fell through to the
historical pre-ANSI rejection. Use the existing standard path for
function designators and pointer-to-array results; no diagnostic
suppression. Address-valued subscripts are represented internally by
pointer addition with an array result type. For unary &, restore the
underlying pointer type before evaluation and clear the lvalue flag,
retaining stack reference accounting. This fixes static &a[1]
initializers and the optimizer's zero-index simplification, which
previously left an address operation around another address value.
For static byte-array bases, use the first packed element instead of
the scalar byte right-justified position. Only ccstmt.c and ccgen.c
change. No new IR format or optimizer policy.

Original base_vla KCC 22/22 formerly compile_fail. Four new shared
sources cover array/function addresses, static char/short array and
row addresses, bit-field and non-lvalue address diagnostics. KCC
110/110; GCC 132/220: base_vla 44 known compile_fail, new array/function
fixture 44 run_fail at exit 5 (local char row pointer difference or
access; GCC root cause not yet identified). Other three fixtures pass
both compilers. GCC implementation unchanged. New manifest v3 adds
88 KCC and 176 GCC cells, 48 shared sources and 3168 shared cells.
Original manifest versions retained. Exact results recorded in
PDP10-C99-ADDRESS-20261201-v66o.tsv in pdp10-testkit. Inventory and
script ownership clean. Guard 816/816; policy 282/282 with 673 rejected
mutations/mode controls. Main phase identity 100/100, 8 further exact
static packed-array comparisons across four CPU profiles/two modes;
24 actual integrated/core/full static-byte executions. The latter
fixture is also added to the persistent phase gate. Inline and
identifier multi-unit phase checks 24/24 each.

Native image+BSS words: KCC/KCPP 35922 unchanged, KPARSE 63919 ->
63940 (+21), KGEN 61197 -> 61210 (+13), KOPT 30016 unchanged. BSS
unchanged throughout; 5/5 native DXRs validate. Native peak RAM and
native guest execution remain unverified. Staged 73 files match
private tested prefix, no shared installation. Candidate compiler SHA256
418d292bd762ed7d017f2f6ae5d7c99902bb31c793b82bd980e2f220f70d594a.
Local evidence $HOME/tmp/kcc-array-address-v66o-20261201-v1.OpryS7.
Next: trigraph phase ordering, then missing compound-literal, restrict
and inline constraint diagnostics. No GCC source modifications.

## v66p trigraph ordering and C-SIX source identity

KCC 4ff4e0d, testkit 1902a892. The old recursive nextch trigraph lookahead
mixed phase 1 with phase 2, so a trigraph-generated backslash could
miss splicing, or splicing could manufacture a new trigraph. Separate
phase1char (decoded physical source, CRLF normalization, all nine
trigraphs) from nextch (phase-2 splicing and line accounting). An
unmatched pair retains the second question mark for overlapping runs;
use the raw decoder's existing single-character lookahead. Distinct
phase-1 saved character and translated lexer replay prevent repeated
translation. Store all lookahead per include and reset on file open;
include at physical EOF does not replay EOF as a character. No new
stream protocol or raw CCSRC change. Existing historical nonstandard
portability modes retain their trigraph enablement policy.

C-SIX/S6REC is syntax-blind storage: uppercase case escapes and @
punctuation escapes preserve original source spelling, including all
trigraph characters directly in the SIXBIT repertoire. S6REC record
ends reconstruct physical LF before translation; a trigraph-generated
backslash can therefore splice across records just as in ASCII. The
converter must not expand trigraphs or join source records. Actual
installed CSIX -e and -e -p match the independent encoder for five
fixtures; CSIX -d restores exact original ASCII. Five source/dialect
combinations yield identical KPT and integrated assembly across host
ASCII, packed ASCII7 and C-SIX (including strict C89/C99 final include
and strict/GNU99 phase order). Two mixed-format include probes and
malformed dangling @ rejection pass. This validates hosted decoding
of native word containers, not native guest execution.

Original strict trigraph fixture KCC 22/22 (22 former compile failures)
and GCC 44/44; new trigraph ordering fixture KCC 22/22, GCC 44/44.
Covers nine substitutions, overlap, no trigraph formation after splice,
multiple backslashes, line provenance and continued comments. Shared
manifest v4 49 sources/3234 cells; historical manifests unchanged.
Exact results in PDP10-C99-TRIGRAPHS-20261201-v66p.tsv. Final guard
860/860 (44 focused KCC trigraph cells included), policy 282/282, 60
contracts/673 rejected controls, split-phase identity 106/106, inline
and identifier phase links 24/24 each. Digraph and _Pragma text tests
pass. Merged inventory and ownership clean. No GCC source modification.

Native image+BSS KCC/KCPP 35922 -> 35983 (+61, image +29, BSS +32);
KPARSE 63940, KGEN 61210, KOPT 30016 unchanged. All five native DXRs
validate. Actual guest execution/physical peak RAM remain unverified.
73 staged files match private tested prefix; shared installation not
changed. SHA256 KCC 1fd8d9c3656273d185b7e6a970e0b59e101b3d01ec4f9d61d98c00275177e35a.
Evidence $HOME/tmp/kcc-trigraph-v66p-20261201-v1.rtp30N.
Next: strict VLA compound-literal, restrict and inline constraints.

## v66q strict C99 constraint repairs and full shared replay

KCC 8c89974, testkit 36833693. Reject variable-length array compound literals
before allocating temporary objects, including typedef and inner VLA
array dimensions. Reject void and function compound literals at the
same boundary. Recover by consuming the invalid initializer without
allocating the forbidden object. Valid incomplete-size array literals
and fixed-size pointer-to-VLA compound literals remain accepted.

Restrict qualification must designate a pointer to an object or
incomplete type (including void), not a nonpointer or pointer to a
function. Base qualifiers on an array typedef apply to its elements.
For declarators, retain a temporary parser-only bit in incomplete
pointer chains, validate when the referent becomes known, and discard
it before completed pointer construction. Nested pointer declarations
and pointer typedefs are checked at the correct level. No persistent
record size or IR format change. Restrict is validated, but its full
qualified-type compatibility semantics remain to be reviewed; it does
not authorize alias optimizations. Existing legal bracket-qualified
array parameters remain supported. Diagnose inline tag-only declarations
at both file and block scope, which previously bypassed declarator
checks. Existing function, pointer, typedef and parameter rules remain.
Freestanding main policy unchanged; no new hosted main restriction.

Three original negative fixtures: KCC 66/66. Thirteen new shared
sources (12 negative and one semantic) add 286 KCC and 572 GCC cells.
Focused KCC 352/352; all 330 negative cells contain intended diagnostics
and no ICE. GCC 484/704: 132 unexpected_compile_success for inline
empty/local tag and typedef declarations, 44 compiler_ice in size_binop
(fold-const.c:1448) for multidimensional VLA compound literal, 44
compile_fail on legal restricted array typedef/pointer-to-VLA fixture.
All shared tests stay active. No GCC source change. Host strict C99
oracle accepts positive fixture and diagnoses all 15 invalid fixtures.
Exact evidence PDP10-C99-CONSTRAINTS-20261201-v66q.tsv. New shared
manifest v5: 62 sources, 4092 cells, previous manifests unchanged.

Full shared KCC replay on final compiler: 1276/1364 pass; exactly 88
compile_fail cells (22 each): c99-limit-arguments-v1.c,
c99-limit-nesting-v1.c, c99-ucn-identifier-v1.c, c99-ucn-narrow-v1.c.
No runtime failures, ICE, timeout or unexpected compile success.
This is the registered shared C99 subset, not the complete KCC matrix
or a claim of full C99 conformance. Exact replay manifest
PDP10-C99-KCC-REPLAY-20261201-v66q.tsv. Guard 1212/1212, policy
282/282, 60 contracts and 673 rejected controls. Phase identity
108/108, existing inline and identifier phase links 24/24 each.
New exact diagnostic test 60/60 cross, 180/180 hosted integrated,
KCPP/KCC1 and KCPP/KPARSE paths (separate host -O0 parser rebuild);
registered in the phase gate. Inventory/ownership clean.

Native image+BSS KPARSE 63940 -> 64092 (+152 image words), KCC/KCPP
35983, KGEN 61210, KOPT 30016 unchanged. BSS unchanged. All five DXRs
validate; native guest execution and physical peak RAM not verified.
73 staged files match tested private prefix; no shared installation.
KCC SHA256 ed128436933facc4a2826a4ff9146832670cf867baa6cf2257662b193395e42d.
Raw local evidence $HOME/tmp/kcc-constraints-v66q-20261201-v1.kobAoE.
Next: macro argument count and conditional nesting, then UCN identifier
and narrow literal support. C-SIX storage and decoding unchanged.

## Installed v66q checkpoint (2026-12-01)

Compiler 8c89974 and DAS/DAS2 0be5de8 are installed together in
$PDP10_PREFIX (/home/theseus/cross). All 81 staged entries verified;
10 updated/new, 71 unchanged. KCC status revision 566ff04, testkit 3bd79f80.
Installed replay exactly matches the staged 1364-cell result ledger:
1276 pass and 88 compile_fail, zero status differences. Installed
policy 282/282, 60 contracts and 673 rejected controls, exact constraint
diagnostics 60/60, identifier multi-unit 22/22, DAS long identifier
phase/spill/DOBJ/link gate pass. No GCC sources or binaries changed.
Native guest execution, native install and peak RAM not verified.
Current selected KCC matrix 44894 cells; 1630 unsupported across 85
sources. Full matrix replay and historical six-source oracle replacement
and stale-test purge remain open. Removed completed inline tag and
obsolete computed-goto implementation TODOs; explicit GNU extended
assembly exclusion remains. Prioritize macro argument count and
conditional nesting, then UCN and wider C99 verification.
Evidence and backup: /home/theseus/tmp/kcc-das-install-v66q-20261201-v1.MFvl6L.

## v66r translation limits and complete call vectors

KCC 9a8f4e8, testkit cac48d4b. C99's 127 macro parameters and 63 nested
conditional groups now pass. The previous MAXMARG=40 check admitted
only 39 parameter slots; MAXIFLEVEL=50 admitted 48 groups. MAXMARG=127
uses the existing signed 8-bit macro count. Variadic macros use one
slot for __VA_ARGS__, leaving 126 named parameters. Encode substitution
indices as 1..127 instead of adding ASCII '0'. The old 8-bit formal-name
prefix length could wrap with many or long parameter names. Store a
NUL-terminated formal-name prefix, compute its length before expansion,
and retain the existing 16-bit body length with an explicit 65535-byte
bound. No persistent symbol-size increase or external stream change.
Expansion argument descriptors allocate exactly the required number;
object-like macros allocate none. Release the array before final rescan.
Formal-name table is transient; allocation failure is fatal, not a
partially defined macro. Conditional arrays have 64 slots including
sentinel, with fatal overflow rather than corrupting parent state.

The original combined argument test first compiled but failed execution:
KGEN's recursive gccabi_collect_args silently dropped the suffix after
64 arguments. Count the complete left-linked list iteratively, then
fill a bounded source-order prefix. Bounded memcpy/tail-call clients
receive the true count; complete ABI clients use four local pointer
slots with an exact heap vector for larger calls. Release vectors on
both normal completion and direct-path rejection. The existing mixed-
width ABI fallback's 256-word block bound is unchanged. No optimization
policy changes. C-SIX source gate passes; no representation change.

Five focused shared fixtures 330/330, KCC 110/GCC 220. The original
argument and nesting tests recover 44 KCC cells. Three additional
fixtures exercise a long formal-name prefix, last-parameter stringize
and paste, redefinition, variadic and nested expansion, 65/127-argument
calls, indirect/nested/mixed-width calls, and skipped conditional groups
at the limit. Shared manifest v6 has 65 sources/4290 cells; older
versions unchanged. Exact ledgers PDP10-C99-LIMITS-20261201-v66r.tsv
and PDP10-C99-KCC-REPLAY-20261201-v66r.tsv. Final shared KCC replay
1386/1430, only 44 compile_fail (UCN identifier/narrow literal, 22 each).
No ICE, runtime failure or unexpected success. Pre-final guard
1322/1322 before the allocation-error-path-only change; final policy
282/282, 60 contracts and 673 rejected controls. Final phase identity
118/118, inline and identifier multi-unit 24/24 each, exact constraints
180/180, new overflow diagnostics cross 20/20 and hosted integrated/
KCPP 40/40. The first phase diagnostic harness erroneously expected
parser rejection instead of KCPP rejection; corrected and clean full
phase replay passed. Merged inventory and ownership audits zero errors.
GCC implementation untouched; concurrent matrix registrations preserved.

Native image+BSS KCC/KCPP 35983 -> 36090 (+107; image +65, BSS +42),
KPARSE 64092, KGEN 61210 -> 61260 (+50), KOPT 30016. All five DXRs
validate. Actual native execution and peak memory remain unverified.
73 staged entries byte-verified, only bin/kcc replaced in shared prefix.
Installed binary SHA256 b8cb34860982d8b9ad59fb4d79a762c2007bd76e19e2d12e99cce4ff9d0aa28c.
Installed focused KCC 110/110, overflow diagnostics 20/20. Backup and
installation evidence /home/theseus/tmp/kcc-install-v66r-20261201-v1.T8TWGv. Raw candidate evidence
$HOME/tmp/kcc-limits-v66r-20261201-v1.3UsDVu. Next UCN identifiers and
narrow literals, then broader conformance; full matrix and historical
oracle cleanup remain open.

## v66s UCN literal conversion

KCC fb0641e, testkit 9774f4af. Share the UCN decoder between C lexer and
preprocessor character expressions. Validate four/eight hexadecimal
digits, forbidden basic characters, surrogates and scalar range.
Narrow execution characters use direct code-point values within the
configured target byte mask, otherwise the nonzero replacement '?'.
Wide characters retain their code points. The existing nine-bit ABI
and legacy seven-bit mode are unchanged. No new 6/16/18-bit char mode;
C-SIX storage and source decoding unchanged. The literal regression
round-trips through actual CSIX and has identical token streams and
assembly for ASCII, packed ASCII7 and C-SIX.

Five new shared fixtures and one KCC execution-mapping fixture;
focused KCC 176/176, GCC 264/308 (44 policy failures, out-of-range
UCN warned but accepted; a diagnostic is present, so not by itself
proof of ISO nonconformance). Exact result ledgers
PDP10-C99-UCN-LITERALS-20261201-v66s.tsv and
PDP10-C99-KCC-REPLAY-20261201-v66s.tsv. Shared manifest v7 70 sources,
4620 cells. Full shared KCC 1518/1540; only 22 UCN identifier compile
failures. Guard 1498/1498; policy 282/282 with 673 rejected controls;
phase identity 124/124, linkage suites 24/24 each, constraint 180/180,
limit 40/40, literal diagnostics and width mapping 40/40. Merged
inventory and ownership clean. Native image+BSS KCC/KCPP 36201 (+111),
KPARSE 64140 (+48), KGEN 61260, KOPT 30016; BSS unchanged. All five
DXRs validate. Native execution and peak RAM unverified.
73 staged entries verified, only bin/kcc replaced; backup /home/theseus/tmp/kcc-install-v66s-20261201-v1.uDXGtk.
Installed binary SHA256 321cb26d83b6a8b79b574873ba21d2b690bd58e73457e1c9e91f0aa461a86214.

Remaining UCN identifiers: C99 5.2.4.1 counts an internal or macro UCN
as one character (63 minimum), but external names as six or ten
characters (31 minimum). Preserve original spelling for preprocessing
stringization and canonical scalar sequence for identity. Require Annex
D identifier ranges, reversible external ASCII names, and extended
internal/macro storage without increasing all symbol records. Do not
truncate encoded names or use hash identity. KIR/KPCODE and linker
namespaces must be checked before declaring this complete.

## v66t: UCN identifiers and complete registered shared C99 replay

KCC 999fc1f; pdp10-testkit 30f8aff1. The registered v8 shared C99 matrix is
1628/1628 passing for KCC (74 sources, 22 profiles); this is not a
claim of complete ISO C99 conformance. The new identifier fixtures pass
132/132, including the original UCN identifier fixture. Raw UCN spelling
is retained in preprocessing tokens, with canonical identity based on
C99 Annex D ranges and lowercase BMP escape keys. Equivalent short and
long UCN spellings identify the same symbol. Sparse interning preserves
63-character internal identifiers without increasing ordinary symbol
records. External keys use reversible ASCII encoding within the
63-byte assembler name limit; longer external keys are diagnosed. The
C99 minimum of 31 significant external characters counted by escaped
spelling is supported. GCC interoperability for UCN external names is
not established. Internal module-local aliases remain distinct between
objects. Function-name literals use the execution character mapping.

Private KIRL/KIRM versions are now 13/14; KPCODED is 29. Older ASCII
streams remain readable, while falsely downgraded UCN streams are
rejected. All compiler phases must be upgraded together for UCN use.
There is no C-SIX or DOBJ format change and no default ABI change.

Evidence: PDP10-C99-KCC-REPLAY-20261201-v66t.tsv (1628 passes),
PDP10-C99-UCN-IDENTIFIERS-20261201-v66t.tsv (KCC 132/132, GCC 132/220),
PDP10-C99-UCN-LINKAGE-20261201-v1.tsv (KCC cross 22/22, hosted split
24/24; GCC cross 0/44). GCC's original identifier fixture has 44 compile
failures; the new identity fixture has 44 compiler ICEs after diagnostics.
All shared negative identifier cases pass both compilers. GCC sources
were not modified. The complete GCC shared matrix was not replayed.
KCC guard 1630/1630, policy 282/282, negative controls 673/673,
phase comparison 130/130, downgraded stream rejection 2/2; C-SIX source
conversion and compilation pass. The matching-source noreturn gate
passes 144 declaration/linkage controls, 16 full split executions and
two older-version rejection controls.

Native image+BSS words: KCC/KCPP 37228, KPARSE 65220, KGEN 61278,
KOPT 30090. All five DXRs validate structurally. KPARSE has only 316
words of nominal address-space headroom, not demonstrated runtime
capacity. Native execution, peak memory and self-hosting remain
unverified; size reduction remains deferred by project decision.

Host installation: all 73 staged entries verified; only bin/kcc replaced.
Installed SHA256 5d6a15bb8d5360a504d9e44c237ed8d41d9f20a3768c09de7ad3e431c876bf4b.
Installed focused replay 132/132 and cross-unit linkage 22/22 pass.
Rollback backup and installation logs: /home/theseus/tmp/kcc-install-v66t-20261201-v1.8ZIhgP.
Native guest phases were not installed.

Remaining work: broader freestanding conformance audit (including
restrict compatibility, standard pragmas, headers and translation-limit
boundaries), complete compiler matrix replay, classification of remaining
unsupported portable tests and historical oracle cleanup. Native memory
optimization and guest execution remain separate work.

## v66u: additional translation limits, restrict, and oracle retirement

KCC f0e89fd; testkit cleanup 5e3aeb7a and shared tests ad2095a0.
Twelve new shared sources exercise individual limits in C99 5.2.4.1
and qualified type compatibility. Nine limit sources cover 12 nested
pointer/array/function declarator modifiers and 63 parentheses,
4095 external identifiers, 511 block identifiers, 4095 macro names,
1023 switch cases, 1023 structure members and enumerators, 63 nested
structure definitions, 4095 wide characters after concatenation, and
15 nested include files. Three restrict fixtures check positive and
negative qualified pointer compatibility. These are individual tests,
not the standard's single-program combined-limit obligation.

Baseline KCC 154/264, GCC 528/528. The KCC candidate passes 264/264;
all 1892 expanded shared KCC cells pass (86 sources, 22 profiles).
Both compiler columns remain active (5676 total shared cells).
No GCC implementation changes. Historical v66g active failures
55/55; 132 invalid originals have verified replacements, preserving
GCC registrations and original evidence. Five obsolete codegen
fixtures and 13 frozen admission scripts removed; two host harness
checks repaired. Inventory and ownership audits pass. Of 128 excluded
KCC portable cells replayed, 124 admitted; four retain native floating
representation exclusions. 1490 remaining unsupported cells across
77 sources are classified and hash-pinned. No additional required
C99 feature was identified in that exclusion inventory. The active
KCC matrix now contains 45458 cells.

Compiler changes: MAXCASE 1023, KPCODED30 (up to 2051 record words),
older compatible readers retain the 2048-word cap. Preserve restrict
as a qualifier in type compatibility, but do not infer alias freedom.
C99 repeated qualifiers accepted. Include contexts are allocated on
active depth; quoted headers resolve using the physical including
file, independent of logical #line names. Literal arena blocks grow
without moving committed literal references. The previous fixed pool
could not hold the 4095-character wide concatenation. Default ABI and
C-SIX representation are unchanged.

Verification: shared and new focused manifests
PDP10-C99-KCC-REPLAY-20261201-v66u.tsv and
PDP10-C99-LIMIT-RESTRICT-REPLAY-20261201-v66u.tsv; exact residual
PDP10-KCC-V66G-RESIDUAL-REPLAY-20261201-v66u.tsv. Policy 282/282,
673 rejected controls; full hosted phase gate passes with 138 assembly
comparisons and existing multi-unit/diagnostic gates. All five native
DXRs validate structurally. Image+BSS words: KCC/KCPP 36872 (-356),
KPARSE 64535 (-685), KGEN 61350 (+72), KOPT 30102 (+12).
KPARSE nominal headroom is 1001 words, not measured heap/stack fit.

Remaining acceptance: fresh complete KCC matrix replay, deeper
standard header and pragma semantics review, combined translation
limits and native guest execution/peak RAM. The registered suite alone
is not proof of full ISO C99 conformance. Native guest phases are not
installed. Full memory optimization remains a separate increment.

Host install: 73 staged entries verified, only bin/kcc replaced.
SHA256 d80fc4779aa9cc2d2e525bf4047d51d7e533c2a3a0694a1fcec6a34848d88d95.
Rollback backup: /home/theseus/tmp/kcc-install-v66u-20261201-v1.FCcXTS.

Installed focused replay 264/264. Testkit 226808ed records the partial fresh
PDP-6 native optimized replay: 1167/2374 completed, 1109 pass and 58
compile-only, no failures. 1207 cells unfinished; full matrix remains open.
