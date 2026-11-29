# Native KCC v64e: inline shared numeric escape loops

Compiler e21c9e7, parent 020f954; DAIMOS-testkit e77fd78.
Policy: KCC-RELOCATION-OPPORTUNITIES-20261129-V63Q.MD.
Predecessor: KCC-SHARED-ESCAPE-MAPPING-20261129-V64B.MD.

CCESCAPE-V64E.H shares the octal and hexadecimal loops between
CCLEX and CCPP without the cost of a native out-of-line function
with multiple pointer outputs. Arguments are local variables,
not expressions with side effects. Ordinary hexadecimal and
fixed-width universal-character decoding share one lexer loop.
The #if evaluator ignores overflow and consumes only the low
nine bits as before; ordinary literals retain error recovery,
dialect-dependent octal warnings/errors and UCN validation.
The digit lookup is bounded to ASCII before indexing ctftab.
Native unsigned accumulation wraps at 36 bits. Hosted accumulation
now explicitly masks to 36 bits, avoiding a spurious additional
narrow-string range diagnostic after hexadecimal overflow.
No KPTA, KIR3 or KPCODED change. Both phases retain their decoder;
this is source consolidation and footprint reduction, not a
cross-phase literal transfer.

## Static native DXR image plus BSS (36-bit words)

| Phase | v64b | v64e | Delta |
| --- | ---: | ---: | ---: |
| KCC | 6300 | 6300 | 0 |
| KCPP | 33623 | 33570 | -53 |
| KPARSE | 60443 | 60414 | -29 |
| KGEN | 70450 | 70450 | 0 |
| KOPT | 29257 | 29257 | 0 |
| Total | 200073 | 199991 | -82 |

The v64b document's total row was off by 1000 words; corrected.
Individual phase measurements were correct.

No KCPP growth. KCC, KGEN and KOPT DXRs byte-identical.
KPARSE cumulative savings since v63t: 4105 words, with KCPP
103 words smaller. KPARSE static headroom: 5122 words in 64K,
1026 below 61440 hard static ceiling, 3070 above 57344 soft
target. Combined static image, BSS and stack limit remains 64K.

## Rejected alternatives

Out-of-line scanner v64c, baseline v64b:

| Variant | KCPP | KPARSE | Delta KPARSE |
| --- | ---: | ---: | ---: |
| Separate hexadecimal and octal helpers | 33583 | 60487 | +44 |
| Simplified interface | 33573 | 60464 | +21 |
| Shared bounded UCN helper | 33585 | 60468 | +25 |

Source diffs, header variants and native logs retained in
HOME/tmp/kcc-numeric-escape-v64c.LPUe1m.
The underlying shared decoding idea is valid; the native calling
convention made these implementations unattractive. Inline
consolidation addresses that specific overhead.

Packed token metadata v64d: KCPP unchanged 33623; KPARSE
60672 (+229). Byte indexing costs outweigh packed table savings
on the PDP-6 native compiler. No source changes accepted.
Evidence HOME/tmp/kcc-packed-token-v64d.sysfa4 (packed.diff,
native.log, DXRs). Both rejected experiments were build
measurements only, not semantic acceptance tests.

Literal pool audit: a simple realloc is unsafe because live
nodes retain literal pointers; contiguous storage also supports
cross-literal byte sharing. A real proportional arena would need
a lifetime and deduplication redesign. Do not count moving an
unchanged fixed allocation to heap as an actual memory saving.

## Validation

- 132 four-stream comparisons byte-identical; 12 generated PDP-6
  program executions passed.
- Full integrated/split gate: 80/80 passed.
- Two focused numeric-literal PDP-6 programs and four-stream
  comparisons in optimized/unoptimized modes.
- Eleven diagnostic comparisons identical, plus intentional
  correction of target-width overflow recovery.
- Independent Python integer oracle: 99 hex cases, all 512
  three-digit octal values and non-ASCII input, actual scanner
  macros executed on both host and PDP-6.
- All five native DXRs build and link; existing notes remain.

Evidence HOME/tmp/kcc-inline-escape-v64e.gwsnND
(native.log, test.log, phase.log, focused.log, stage.log).
Focused evidence HOME/tmp/kcc-inline-escape-test-v64e.uxchy7o6.
Staged archive local.tar.gz in build directory.
SHA256 c7d3f119fabac68483bb22e0d67b9cdd0c3b56da97af37b5d3afd0cca5d703f6.
Installed bootstrap unchanged. Native compiler execution under
DAIMOS, actual peak working set and compilation speed unmeasured.

## Next candidates

Character constants and quoted identifiers could use the common
scanner in KCPP, but removing the parser decoder also requires
moving string escape processing. A cheap diagnostic association
and compact literal transport must be established before a
combined transfer; prior measured diagnostic and string designs
exceed the cost threshold. The small C++ attribute scanner would
need preserved raw lookahead location and string barriers.
Do not aggregate unrelated savings to conceal an expensive
transfer. Approval is required before committing a relocation
approaching or exceeding 0.5 added KCPP words per removed
KPARSE word. KGEN/KOPT changes remain deferred for this pass.
