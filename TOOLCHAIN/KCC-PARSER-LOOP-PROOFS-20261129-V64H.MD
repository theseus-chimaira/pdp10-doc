# Native KCC v64h: parser loop entry and conditional proofs

Compiler 77deb92, parent ce95ef0 (findconst correctness fix),
previous baseline 100e365 (v64g). DAIMOS-testkit a39670b;
PDP10-testkit d57fa4be. See
KCC-DEFERRED-INTEGER-DIAGNOSTICS-20261129-V64G.MD and
KCC-RELOCATION-OPPORTUNITIES-20261129-V63Q.MD.

## Semantic relocation

KGEN no longer links the legacy loop-entry evaluator in CCEVALGEN.
CCLOOPPROOF-V64H.H is included by CCEVAL. It evaluates a bounded,
read-only subset of the final typed loop condition without copying
or allocating an expression tree. The KIR writer computes the
entry proof after bindopt and marks Q_FOR with NF_FOR_ENTRY_V64H
(octal 040000). The split generator consumes this fact; integrated
KCC computes it locally with the same evaluator. The existing
empty-body/empty-increment loop case is retained. The proof only
models full-word integer operands; volatile accesses, wide
operands, unknown initializers or operators, invalid divisions
and excessive depth are rejected. Only simple constant direct
assignments provide initializer bindings; the rightmost wins.
Unsigned arithmetic is masked to the target word, comparisons
use the signed or unsigned operand type, and signed division
guards both zero and minimum/-1. The proof is not a general
constant evaluator and can conservatively decline old optimizations.

CCDECL already implements the conditional shape test. Export it
as query_normal_v64h, reuse it in the integrated generator, and
revalidate marked Q_QUERY nodes in the final KIR writer. KGEN
consumes the checked NF_QUERYNORMAL flag instead of duplicating
the recursive shape check. The only Q_QUERY constructor is in
CCSTMT, not KGEN; backend-only label/return/discard changes do not
introduce new conditional-expression operands.

KIR4 changes the semantic meaning of flags, not record size.
The reader rejects NF_FOR_ENTRY_V64H on non-Q_FOR nodes. The
KIR3 and KIR4 headers are incompatible; install matching KPARSE
and KGEN together. KPTB and KPCODED unchanged.

## Correctness defects

The old loop evaluator could divide by zero during compilation
of a nonconstant loop condition with a known zero initializer.
Reproduced on the hosted v64g compiler (status 136); corrected
compiler compiles the source without crashing, with no entry
proof. The undefined source is not executed.

The more accurate entry proof exposed an independent preexisting
CCOPT findconst error. It could delete a MOVE defining AC1 even
when a jump to the shared epilogue observed that value, because
the later arithmetic consumer was converted to immediate form.
v64h1 retains definitions live on control-flow or skip edges,
uses rincode for intervening AC/operand references, and retains
a definition when the consumer also uses the same accumulator.
A standalone previously recognized loop with f(7) reproduces
old PDP-6 exit 1 versus corrected exit 0. No workaround or
suppression of the newly valid proof is used.

## Static native DXR image plus BSS (36-bit words)

| Phase | v64g | v64h | Delta |
| --- | ---: | ---: | ---: |
| KCC | 6300 | 6300 | 0 |
| KCPP | 33681 | 33681 | 0 |
| KPARSE | 60267 | 60822 | +555 |
| KGEN | 70450 | 69968 | -482 |
| KOPT | 29257 | 29257 | 0 |
| Total | 199955 | 200028 | +73 |

Measured intermediate builds: loop proof +528 KPARSE/-364 KGEN;
conditional validation +27 KPARSE/-145 KGEN; findconst fix
+27 KGEN. KCC, KCPP and KOPT are byte-identical to v64g.
Combined growth is 73 words. KPARSE has 4714 static headroom
within 64K and 618 words below the hard static ceiling; KGEN
still exceeds that ceiling by 8528 words. No additional fixed
node or wire words are allocated; peak runtime RAM and speed
are unmeasured.

## Validation

- All five native DXRs build and link.
- 132 KPTB identities and KIR4 annotation comparisons; 104 loop
  proofs, seven existing marked query nodes retained, zero
  cleared marks in this corpus. 131 backend byte-identities.
- The one optimized change in CCSYM retains the initial loop
  test when the conservative proof declines it.
- Twelve generated PDP-6 corpus executions pass.
- Eleven focused loop flag checks per mode and two focused
  PDP-6 executions pass, including unsigned wrap, wide value,
  volatile, invalidated initializer and short-circuit cases.
- Zero-divisor compile-only regression, one malformed flag
  rejection and both mixed KIR version rejections pass.
- Standalone prior-return bug fixture executes both old and
  corrected integrated output with expected exit 1 and 0.
- Integrated/split phase gate 80/80 passes on final source.
- Initial fixture opcode oracle omitted DAIMOS defines; fixed
  and rerun. Initial optimized execution exposed findconst bug;
  corrected it rather than suppressing the entry proof.

Evidence HOME/tmp/kcc-loop-entry-v64h.GOEGn7
(native-bugfix.log, phase-accepted.log, test-accepted.log,
zero-base.log, return-arg-old.log, return-arg-new.log,
return-regression.log, stage.log, local.tar.gz).
Corpus HOME/tmp/kcc-loop-entry-v64h.rwv4nxur;
return fixture HOME/tmp/kcc-return-test-v64h.Rn9mkf.
Archive SHA256:
bff86dc8eef48890798e6cb620438ea36b5454a44b1036a4e61d4c56b886c758.
Staged only; installed bootstrap unchanged. Complete native
compiler execution under DAIMOS, peak runtime working set and
timing remain outstanding.

## Next semantic transfers

Label presence and statement termination can share the parser's
existing labchk and move conservative control-flow facts upstream.
Then investigate induction recognition and pure-expression/
absolute-value equivalence. Induction AC allocation remains in
KGEN. Continue measuring both phases and the total. The user
explicitly permits intermediate KPARSE growth beyond the former
1173-word margin during this stage; final 56K preferred and 60K
hard static targets and combined 64K limit remain unchanged.
