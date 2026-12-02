# p10perf KA10 dynamic nominal timing v4 (2026-12-03)

## Scope and model identity

The installed `p10perf-ka10-v4.cjs` extends the nominal KA10 v3 model
documented in `P10PERF-KA10-KI10-INTEGRATION-20261202-V2.MD`. The historical
configuration remains DEC-10-HGAA-D (May 1968), one MA10 1 us core module,
KM10 fast accumulators, and ordinary unrestricted KA10 operation. These
timings are estimates for compiler comparison, not calibrated wall time.

The activation switch is unchanged: `P10PERF_KA_V1=1`. The report retains
`P10PERF_KA_V2` aggregate records and the `p10perf-ka10-v2` analyzer schema.
The SHA256 model identity changes, so profiles from v3 and v4 must not be
compared as timing baselines. v4 uses the same fixed-size opcode counters,
does not allocate guest RAM, and does not produce an instruction trace.

## Dynamic timing changes

### Indexed local byte pointers

GCC and KCC generate `DPB` and `LDB` with indexed byte pointers, notably
`POINT 9,0(17),8` for local stack arrays. The v3 model deliberately left
these unpriced. v4 now prices an ordinary local pointer with X=1..15 and
I=0, including the 280 ns inner indexing cost from DEC's C4/C5 address
timing. The existing base plus 150 ns times P+S, fast-memory adjustments,
and word-boundary rollover remain unchanged.

No additional guest memory read is performed. The PCjs second-stage
effective-address decode has already read the index accumulator; the model
observes its value in `regLA`, checks the resolved address against `regEA`,
and then prices the byte operation. Missing or inconsistent index values,
noncanonical P/S, pointer I/unused bits, rollover beyond the supported
address, and extra decode phases remain unpriced. The model also checks
the observed before/after byte pointer for increment instructions.

### Indexed BLT destination

GCC emits stack-copy operations such as `BLT 0,0777777(17)`. v3 required
the instruction's outer EA to be completely unindexed. v4 permits ordinary
indexed, non-indirect destination addresses. Add the normal outer address
timing once at BLT startup (970 ns plus any index surcharge), then charge
the existing per-transfer costs. The PCjs repeated steps must retain the
same fetched instruction and final EA, and each actual read/write pair
must match the grouped transfer. Indirect, aliasing, interrupted or
otherwise inconsistent transfers are not silently assigned a cost.

## Verification

All five KA10 testkit suites pass against the installed v4 runner:
v1 core, v2 division/byte/BLT, floating, JFFO/JRA control, and new
`tools/test-p10perf-ka10-indexed-v1.py`. The new regression executes
indexed and direct byte operations and an indexed three-word BLT in PCjs,
checks guest data, opcode timing and BLT step grouping, and rejects a
missing or incorrect index witness and an indirect pointer. Direct
byte-pointer and direct BLT timing regressions remain unchanged.

The new test is registered as manual in `SPECIAL_TESTS.tsv`. The testkit
v6 script ownership audit passes with zero issues (639 scripts).

Six compiler-generated semantic cells ran successfully on KA10 with the
same source-derived model identity; all 2,565 executed instructions were
priced. The cells were:

| Compiler/optimization | Registered semantic fixture | Priced / executed | Nominal ns |
| --- | --- | ---: | ---: |
| GCC base -O0 | runtime-reduce-dimode-bitwise-basic | 625/625 | 1,495,030 |
| GCC base -O2 | runtime-reduce-dimode-bitwise-basic | 308/308 | 698,180 |
| GCC base -O2 | runtime-reduce-dimode-mul-basic | 440/440 | 1,063,590 |
| KCC base opt | runtime-reduce-dimode-mul-basic | 758/758 | 1,953,900 |
| GCC base -O2 | runtime-stack-array-temp | 141/141 | 443,490 |
| KCC base opt | runtime-stack-array-temp | 293/293 | 931,700 |

Before v4, the five samples excluding GCC -O0 had 48 unpriced of 1,940
instructions: 40 DPB, 7 LDB and 1 BLT. Under v4 all 1,940 are priced.
The GCC -O0 versus -O2 same-workload comparison reports 1,495,030 to
698,180 nominal ns (-53.2999%). Both guest semantic runs passed. This
is a valid comparison under the declared nominal model, not proof of
historical hardware accuracy or a full RAM/stack acceptance decision.

Final model identity:

    b812e5c218d8a63c61c54f4d11de06fd8b3a272364ae903e63b51dc210d837b2

Installed SHA256 (`$PDP10_PREFIX/bin`):

    p10perf-ka10-v4.cjs  f26d84d8590985cff02c03d04bccd817e00276c1c1368e4a4578dff308b812b4
    p10run-js-v1         d0bcd5194187c09b4e0ddf137e65d63ff08ebcd6ca96e9d7f2fe69241ecb04ba

The installed runner also contains pre-existing CTY/timer worktree
changes. Only the KA10 model selection is part of this milestone's
runner change; the installed hash describes the actual tested snapshot,
not the KA10-only source commit in isolation. Unrelated KI10 and KS10
modules were not replaced.

Private reproducible run directory:

    $HOME/tmp/p10perf-ka10-coverage-v4-final-20261203

## Remaining KA10 work

The six successful compiler cells establish complete coverage only for
these workloads. Expand dynamic opcode sampling before generalizing the
coverage claim. Peak AC17 stack use, validated against actual reserved
stack bounds and linked BSS, is still unmeasured on KA10; do not report
it as zero. Likewise, add observed core/fast memory request accounting
with independently checked fetch and operand access semantics. Retain
unpriced unsupported byte pointers, exceptional floating/division paths,
PCjs-unimplemented UFA/DFN, and interrupt/paging cases until a real
workload and suitable reference justify adding them.
