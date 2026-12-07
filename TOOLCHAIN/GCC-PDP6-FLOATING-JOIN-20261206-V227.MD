# PDP-6 GCC remaining normalized FP form joins (G5, v227)

## Exact current inventory

The v226 inventory is bound to the corrected v225 compiler and
identical rebuilt archives. All 18 pending ordinary rounded
accumulator-result FP forms now have finite contextual policies.
No compiler, assembler or arithmetic-model change.

| Opcode | Forms | New intervals |
| --- | ---: | ---: |
| FADR 144 | 6 | 30008 |
| FSBR 154 | 4 | 23126 |
| FMPR 164 | 4 | 10680 |
| FDVR 174 | 4 | 10680 |
| Total | 18 | 74494 |

Re-run original FPADD and FP166 static suites: 85536 and 55296
exact intervals, 96 FP166 fixed path components. Retain historical
sample identities and model hashes. Use existing independent
fp6_addsub, fp6_muldiv and normalization references, not observed
result registers as model inputs. The add/sub tail is the original
521 ticks; derive mul/div tails 6371/6071 by subtracting the
independent fetch schedule from all eight historical fixed path
components per opcode. No new fitted constant. Full-word indexed
addressing uses the existing carry model and actual AC/operand
request order.

The harness independently checks result, next IT0 PC, every fast AC,
memory operand preservation, normalization entry AR/MQ/exponent and
elapsed normalization ticks. For add/sub it also checks ET0,
preparation and FAT arithmetic intervals. Use nonzero normalized
operands, all signs, exponent gaps 0..254 in both orders for the
dedicated add/sub sweep, selected fractions and near cancellation at
all 26 fraction-bit positions. Mul/div uses selected nonexceptional
exponent/fraction pairs. 28466 fast-disjoint, 30690 core, 5296
operand-AC and 10042 operand-index intervals, including explicit AC
and core boundary samples. All 74494 measured intervals match the
separate predictor exactly. Five negative sample controls reject.
Two independent full runs give byte-identical reports, vectors and
prediction/sample TSVs.

## Scope and ledger

Executive mode, core code, one 16K core bank and fast ACs, no
interrupts. The ordinary normalized FP policy is distinct from
v225's nonnormalized zero-operand conversion sequence. The shared
FADR AC1/AC form retains its separate 24 conversion occurrences
and their existing v225 evidence, while its ordinary context is
now joined to v227. Preserve the three conversion-only policies.
No extrapolation to zero/nonnormalized operands, exceptional paths,
arbitrary flags, deeper addressing or memory configurations.
The conditional unlinked DPB policy from v224 and the terminal HALT
policy retain their original bounds. All 2254 current forms have
bounded policies; not all are unconditional time prices.

The exact retained V5 host sources/binaries and committed DSH
Makefile snapshot are still the subject. Publication first rejected
additional concurrent DAS manual/Makefile/source drift after the
measurements. Bind the unchanged V5 DAS.SIXMD snapshot too, preserve
measurement-time and publication-time drift separately. No newer
host/native acceptance inferred. No new standard guest runs.
Synthetic/observer/producer rebinds remain open. No source coverage
or production readiness assertion. G2/G5-G7 remain open.
source_complete=false, deployment_ready=false.

## Reproduction

Work: HOME/tmp/gcc-fp-join-v227.b4TSSWWs; private prefix:
HOME/tmp/gcc-floating-join-v225.zEfwlFQc/prefix-v225.
Run misc/compat/test-aap-price-fpadd-v1.sh and
misc/compat/test-aap-price-fp166-v1.sh. Registered script
 tools/audit-gcc-pdp6-floating-join-v227.py with --prefix, --work,
--output, separately run-v227 and repeat-v227. The current ledger
is PDP6-GCC-FORM-REBIND-20261206-V227.json.
Final manifest: PDP6-GCC-FLOATING-JOIN-FINAL-20261206-V227.json.
SHA256: 5a345c697a1e63c2a11addd21d6e7ddf3476f6dfec6c65808725e74da7941ce7.
