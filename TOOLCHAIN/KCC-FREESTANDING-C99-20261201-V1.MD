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
