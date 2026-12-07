# DSH: in-place token-to-AST compaction (v21)

V22 releases unused compact argument and node capacity before
evaluation; see DSH-AST-TRIM-20261207-V22.MD. The original v21
measurements below describe the retained-capacity implementation.

## Implementation

Lexer tokens and AST argument records now share struct dsh_token.
The parser supports either a separate destination array or the exact
mutable input array; other overlap is outside its contract. The input
cursor is monotonic. Each ordinary argument consumes one token and
produces one record in the consumed prefix. The substitution operator
is consumed before the bounded command is assembled in its output
record; its following input words are not overwritten. The first
redirect for a direction inserts its record before the current node's
argv, moving only that node's already consumed arguments backwards.
The consumed operator provides enough room before the unread path.
Repeated redirects reuse the existing path record. Previously published
node arguments and redirection pointers remain stable. All existing
quote masks, substitution flags, node/argument limits, and grammar
semantics remain. No incompatible pointer aliasing between token and
argument structures.

The executor allocates only the node arena at the parse boundary.
It transfers ownership of the original token arena to the temporary
AST, clears the script descriptor, and releases both arenas after
execution (also on parser failure). Nested SOURCE and function calls
retain the active data and use the emptied script workspace. Persistent
function definitions still make independent copies of their actual
node and argument/path records. No extra overlay transition or new
media access. This is a more compact AST transition, not a bytecode
executor.

## Memory trade-off

For T input tokens and N allocated nodes, v20 used 17*T token words
plus 16*T argument words and 9*N node words at parse time. V21 uses
17*T plus 9*N, saving 16*T (up to 512 words at the 32-token limit).
Two allocation headers remain during parsing. For eight tokens the
payload is 264 -> 136 words before node storage. These are exact
native record costs, not measured whole-process high-water values.
During execution v20 released its 17*T input block and retained the
16*T argument arena. V21 retains 17*T in the original token block
and a separate node allocation: one extra word per original token
and two extra allocator header words compared to v20. Persistent
functions also cost one extra word per copied argument/path record.
Unused syntax slots and unused node capacity are not yet returned
in place; actual heap fragmentation and runtime peak remain open.

## Matched GCC v248 build measurements

| Profile | DXR image octal | BSS octal | Initial logical words |
|---|---:|---:|---:|
| v20 minimal monolithic | 025257 | 001002 | 12481 |
| v21 minimal monolithic | 025126 | 001002 | 12392 |
| v20 minimal overlay | 021302 | 005303 | 12693 |
| v21 minimal overlay | 021345 | 005113 | 12608 |
| v20 standard, all features | 030020 | 001023 | 13875 |
| v21 standard, all features | 027667 | 001023 | 13786 |

Initial size is DXR image + BSS + 02020 octal. Recomputed v20
minimal overlay total corrects the earlier two-word reporting error
(12693, not 12695). No binary change to v20. V21 saves 89 image
words in monolithic/standard profiles. Overlay resident image grows
35 words, BSS falls 120 words, net initial saving 85. Parser payload
2230 -> 2106 words, startup 380 unchanged, window 2240 -> 2120,
bundle 2622 -> 2498. The shared packer verifies the final pair.
Rounded initial overlay extent 13312; PS samples 14336 in all three
new live runs. Initial 12K deficit 320 words before heap. No new APR
page, complete VM high-water or execution-speed saving proven.

## Verification

New equivalence fixture exercises 29 input cases at every node
capacity 0..16 (493 comparisons per run), including empty, quoted,
redirected, substituted, conditional, looping, CASE, function,
background, pipeline, wide and malformed inputs. Compares diagnostics,
node links, argument text/masks/type and redirect paths, verifies
arena guards and unused token slots, and independently checks a
multiple-redirection result. Host, native GCC v248 SIMH and AAP PASS.
Existing direct parser fixture had an obsolete u_put_s6 output stub
following the v19 output change; corrected to u_putc. Updated host
fixtures use shared token type. Direct parser, compact AST ownership,
grammar, expansion, RUN, builtin, sparse-state, positional, startup,
history and fixed-limit regressions PASS. Standard link PASS.
No new compiler or assembler defect identified; prior pipeline PID
warning remains.

Three DCS diagnostic runs using the prebuilt 96K KCC kernel, accepted
DAS V14 artifacts and GCC v248 DSH: AST/redirection/multiline SOURCE
23/23, expansion/alias/glob/substitution/nested SOURCE 33/33,
background worker isolation/control/substitution 10/10 PASS.
All orderly HALT, all D6FS CLEAN. No new KCC compilation. Pipeline
root-I/O, full-GCC boot, full language/job-control conformance,
maximum stack/VM and DTFS/TSFS media acceptance remain open. No
bytecode executor, kernel change, production installation or commit.

Tests in daimos-testkit:

    tests/validation/daimos-dsh-inplace-ast-20261207-v21.sh
    tests/validation/daimos-dsh-compact-ast-live-20261206-v11.sh
    tests/validation/daimos-dsh-expand-live-20261206-v17.sh
    tests/validation/daimos-dsh-grammar-live-20261206-v15.sh background

Evidence under HOME/tmp:

    dsh-inplace-ast-v21.OmCqDe
    dsh-inplace-ast-test-v21.o9THNo
    edcore-dsh-live-v4-kcc-off.AN4Y7H
    edcore-dsh-live-v4-kcc-off.nWaesz
    edcore-dsh-live-v4-kcc-off.BzoZae

Next: expose actual compact output count and reclaim unused argument
and node capacity before evaluation if the total code/RAM trade-off
is favorable. Measure process VM high-water and consider more compact
executable representation. Keep parser pinned and all existing limits.
