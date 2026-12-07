# DSH: shared grammar and table-driven source emission (v15)

The escaped-keyword defect recorded below was repaired in v16; see
DSH-EVALUATOR-TAIL-20261206-V16.MD. The measurements below describe v15.

## Grammar representation

The parser and resident multiline depth scanner now use one
19-entry packed SIXBIT keyword table. Each key occupies one word:
up to five SIXBIT characters and a length in the unused low six
bits. Opening and closing keywords have contiguous ordinal ranges.
Parser stop masks use the keyword ordinals, reserving bit zero for
closing parentheses. Command and AND/OR dispatch avoid repeatedly
classifying the same token. Existing token types, quoted-token check,
limits and diagnostics remain. This is not a new grammar.

The AST-to-source emitter for background groups now uses small
immutable emission programs indexed by node type. Printable bytes
are literal source, six control bytes select child nodes, optional
ELSE, first/remaining argument words, or a record boundary. SIMPLE
and CASE retain their special handlers. The existing AST executor
is unchanged; this is not yet a shell bytecode executor or an
external serialized format. Recursion, source record length limits,
error propagation and existing worker process/pipe transport remain.
No extra overlay transition or new heap allocation is required.

## Existing substitution defect corrected

The v14 emitter treated the stored substitution command as an
ordinary word, losing the DSH_SUBST_ARG marker. The host control
with the saved v14 executor confirms ECHO $(ECHO X) was serialized
as ECHO ECHO X. V15 emits $(, the bounded stored command, and ) at
the correct argument index. The old parser's bounded standalone
substitution grammar is unchanged. Direct and background-worker
substitution are now checked, including surrounding arguments.
The correction costs 43 image words compared to the intermediate
v15 emitter-only build; it is not omitted to improve size results.

A separate pre-existing issue remains: outside quotes, the lexer
sets literal/quote masks for backslash but does not set the token's
QUOTED bit. The shared classifier retains the previous check, so
escaped reserved words can be misclassified, including when literal
words are escaped by the background emitter. This discrepancy with
DSH_DESIGN is recorded in the open TODO; no silent change of the
substitution admission rules or general quoting contract in v15.

## Matched GCC v236 build measurements

| Profile | DXR image octal | BSS octal | Initial logical words |
|---|---:|---:|---:|
| v14 minimal monolithic | 027214 | 001002 | 13470 |
| v15 minimal monolithic | 026655 | 001002 | 13247 |
| v14 minimal overlay | 023012 | 005543 | 13693 |
| v15 minimal overlay | 022715 | 005303 | 13472 |
| v15 standard, all interactive features | 031415 | 001023 | 14640 |

Monolithic and standard save 223 image words. Overlay saves 61
image and 160 BSS words, 221 total. The parser payload is now
2219 words (formerly 2383); startup remains 380. The shared
packer verifies a 2240-word window (21 words reserve) and a
2611-word bundle including 12 metadata words. Rounded initial
extent remains 14336 words. Initial deficit to 12K is 1184 words,
excluding dynamic heap; PS samples 15360 in both new live runs.
No further APR-page, high-water or execution-speed saving proved.

## Acceptance

Host grammar fixture checks 24 keyword/nonkeyword values including
quoted/nonword variants, multiline depth and underflow, 19 exact
emission cases and injected output failures. The old v14 emitter
was also run against the pre-correction fixture, including the
reproduced substitution loss. Direct lexer/parser, compact AST,
packed RUN, builtin classification, sparse state, positional,
startup and fixed-resource contract host tests PASS. Standard
GCC link passes the initial limit. The corrected overlay pair
passes the shared packer verification.

Two real-DCS diagnostic runs using the prebuilt 96K KCC kernel,
GCC v236 DSH and accepted DAS V14 artifacts: grammar suite 25/25
PASS, background-worker suite 10/10 PASS. Tests include IF/ELSE,
FOR/WHILE/UNTIL, AND/OR/NOT, CASE, groups, parentheses, functions,
quoted keywords in ordinary execution, direct substitution and
multiline SOURCE. Background suite checks isolation, list/status,
IF, FOR and corrected substitution. Both orderly HALT, D6FS CLEAN.
No new KCC compilation or compiler defect identified. No full
language/job-control suite, source-matched full-GCC boot, pipeline
root-I/O, peak memory or physical tape qualification. Parser stays
pinned, no extra overlay reads. No installation or commit.

Tests in daimos-testkit:

    tests/host/daimos-dsh-grammar-20261206-v15.sh
    tests/validation/daimos-dsh-grammar-live-20261206-v15.sh

Evidence under HOME/tmp:

    dsh-grammar-v15.sjYkno
    edcore-dsh-live-v4-kcc-off.BntEqA
    edcore-dsh-live-v4-kcc-off.0vC4p6

The next structural evaluation should compare a compact executable
representation with the AST and source worker transport, accounting
for resident decoder code, startup/worker cost, heap, stack and
media I/O. Do not equate the emission program with that interpreter.
