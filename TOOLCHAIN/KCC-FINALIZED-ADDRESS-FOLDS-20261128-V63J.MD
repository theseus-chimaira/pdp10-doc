# Native KCC v63j: finalized address and copy folds

Compiler c406165, parent 76c53d5. DAIMOS-testkit 734f5d1;
PDP10-testkit 66512950.

KPCODEC (numeric version 12) retains the v11 record layouts.
The remaining local address and copy folds in flushcode are moved
into the shared final-output matcher cclate-v63j.h. KGEN retains
initial identity cleanup, label-dependent optjrst and foldtrna,
including the latter's ring-overflow path.

The relocated rules include test-register copies, mask/zero tests,
constant index displacement, SETZB/SETOB result forwarding and
copied-address stack and double-word loads. An index adjustment
may be removed only if its resulting value is overwritten or
proved dead, and the displacement fits the signed 18-bit range.
The mask/zero fold retains the conditional skip in its original
slot. The copied-address load retains the two accesses in their
original order; the existing pair matcher may combine them.

Local liveness recognizes simple test skips and ignores conditional
writes as proof of death. Unknown operations, indirect addressing
and control-flow transfers remain conservative barriers. Production
calls continue to use an all-live exit mask. No inter-block liveness
or complete control-flow analysis is claimed. Address folds operate
under the compiler's ordinary data/stack-address conventions.

## Native static image plus BSS (36-bit words)

| Phase | v63i | v63j | Delta |
| --- | ---: | ---: | ---: |
| KCC | 6300 | 6300 | 0 |
| KCPP | 30522 | 30523 | +1 |
| KPARSE | 65552 | 65624 | +72 |
| KGEN | 73741 | 73104 | -637 |
| KOPT | 28446 | 29074 | +628 |
| Total | 204561 | 204625 | +64 |

KGEN saves 637 words and exceeds 65536 by 7568 words. KPARSE
exceeds 65536 by 88 words. The front-end size changes arise from
different hosted-compiler code generation, not new front-end
functionality. KOPT BSS remains 4908 words.

## Validation

- 236 differential pairs, 213 byte-identical; all unoptimized
  comparisons identical. 23 optimized differences.
- 20 successful PDP-6 program executions, eight expected existing
  parser rejections, no new guest failures.
- Integrated/split phase identity gate: 80/80 passed.
- 31 malformed operation records, six malformed block streams,
  two incompatible stream versions rejected.
- Focused matcher tests exercise live index rejection, conditional
  overwrite, mask/zero folding, result forwarding, stack copies,
  double-word loads and source-index clobber rejection, in addition
  to earlier signed-extension and pair-matching tests.
- KPCODE transport bytes unchanged at 62287177 across the corpus.
  Assembly instruction lines 446694 -> 446895 (+201, about 0.045%).
- All five native DXRs build and link.

Evidence: HOME/tmp/kcc-late-v63j.OreqL5 (native.log, test.log,
phase.log, stage.log, local.tar.gz).
Differential evidence: HOME/tmp/kcc-late-v63j.dv5t7g4o.
Archive SHA256:
ab1bad6af31e03d181bd6f9f883a51273f4b935636d7e121e63a3ee0013081ae.
Installed bootstrap unchanged; native compiler guest execution,
peak RAM and execution-speed measurements remain outstanding.

## Remaining work

optjrst is also called during code generation; removing only its
late invocation will not remove its implementation from KGEN.
foldtrna requires the live ring at automatic overflow and can
modify successors before final output. Further transfer requires
a verified instruction-finalization and skip-boundary contract,
not duplicate implementations. Cross-block live-out analysis
remains open. Reassess the larger phase imbalance, including
KGEN-to-KPARSE tree analysis and KPARSE-to-KCPP lexical processing.
