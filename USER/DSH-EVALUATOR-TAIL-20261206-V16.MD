# DSH: evaluator tail transitions and lexical quote preservation (v16)

## Implementation

LIST, AND, OR and IF share condition/result handling. The selected
final branch, GROUP body and selected CASE body reuse the evaluator
frame rather than recursively calling the status-publishing wrapper.
Only condition evaluation and operations whose result is still needed
recurse. The wrapper still publishes every observable command status.
FOR and CASE use separate helpers; CASE selection returns a body index
and releases pattern/value scratch before executing that body. Native
GCC v236 assembly shows the general evaluator frame reservation falling
from 045 octal (37) to 7 words. The fixed 1024-word stack reservation
is unchanged; this is a frame-size measurement, not a measured maximum
stack or VM high-water. No bytecode executor or extra overlay transitions.

Backslash outside quotes now sets DSH_T_QUOTED along with the character
masks, preventing escaped reserved words from becoming grammar tokens.
The existing bounded substitution parser admits unquoted words only;
escaped input inside that restricted substitution is now rejected rather
than silently flattened and losing its quoting. No new substitution
syntax is introduced. Empty quote fragments within nonempty words such
as I''F also retain lexical quotedness through source emission: a spare
bit (35) of the first quote-mask lane marks words with no quoted
characters but a quoted fragment. The emitter reproduces an empty quote
prefix. The flag is outside both 32-bit character lanes and expansion
ignores it. No token, argument or AST record grows. The marker survives
existing AST/function copies; all ordinary quote character bits remain
unchanged.

## Matched GCC v236 build measurements

| Profile | DXR image octal | BSS octal | Initial logical words |
|---|---:|---:|---:|
| v15 minimal monolithic | 026655 | 001002 | 13247 |
| v16 minimal monolithic | 026755 | 001002 | 13311 |
| v15 minimal overlay | 022715 | 005303 | 13472 |
| v16 minimal overlay | 023002 | 005303 | 13525 |
| v16 standard, all interactive features | 031515 | 001023 | 14704 |

Initial demand grows 64 monolithic/standard words and 53 overlay
words. The parser payload is 2230, startup 380, bundle 2622, window
2240. Shared packer verification passes. Rounded initial overlay extent
remains 14336 words. PS sample remains 15360; no peak-memory reduction
or instruction-speed improvement claimed. Initial 12K deficit is now
1237 words before heap. The reduced evaluator stack demand must be
measured under worst-case nested execution before reducing the reserve.

## Verification

Host grammar: 24 classifier values, all 19 escaped keywords, 21 emitter
cases, syntax and injected write failures PASS. Direct lexer/parser,
packed RUN, builtin dispatch, sparse state, compact AST, positionals,
startup and fixed-resource contracts PASS. Standard link PASS.
The first v16 build passed 22/22 focused live tests and 25/25 v15
normal grammar probes. The final v16 build with empty-quote marker
passed all 24 focused live probes including literal, escaped and
empty-fragment keyword background groups, expansion with empty quote
fragments, status propagation, short circuits, CASE/no match, FOR,
RETURN/EXIT and nested tail transitions. All three D6FS postflight
checks CLEAN. Diagnostic guest uses prebuilt 96K KCC kernel with
GCC v236 DSH and accepted DAS V14 artifacts, not a new KCC compilation.
No new compiler fault identified. Full conformance, pipeline/root-I/O,
full-GCC boot, memory high-water and tape-I/O acceptance remain open.
No kernel changes, installation or commit.

Tests in daimos-testkit:

    tests/host/daimos-dsh-grammar-20261206-v16.sh
    tests/validation/daimos-dsh-tail-live-20261206-v16.sh

Evidence under HOME/tmp:

    dsh-tail-v16.hPVtO9
    edcore-dsh-live-v4-kcc-off.CUoE77
    edcore-dsh-live-v4-kcc-off.iDDOcV
    edcore-dsh-live-v4-kcc-off.Eemgr8

Next: evaluate compact execution representation and eliminate duplicate
expansion/scratch paths; do not lower fixed limits or assume that
smaller frames alone reduce physical VM. The previously documented
backslash/quoted-keyword defect is closed by the focused tests above.
