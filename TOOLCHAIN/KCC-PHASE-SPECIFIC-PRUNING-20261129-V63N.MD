# Native KCC v63n: phase-specific dead-code elimination

Compiler 52bf10d, parent 5ed7eff; DAIMOS-testkit 4084286.
No KPT7, KIR2 or KPCODEC format change.

The native linker currently has no function-level garbage collection.
A survey of the actual native assembly references found parser-only
symbol-table, type construction and conversion routines still present
in KGEN. The source now conditionally excludes these routines from
the compact DAIMOS generator. Integrated, CORE and relevant historical
debug builds retain their source-scope machinery. KGEN retains type
interning, compatibility, label allocation and creation/release of
backend-owned symbols. KIR owns imported graph symbols; its graph
release follows gencode(), so the compact generator does not invoke
the parser's local-scope cleanup.

KPARSE does not need the PCODE mnemonic/flag/register-change tables.
KOPT needs the first two tables for output but not the allocator's
register-change table. These unused tables are omitted at compile
time. No additional persistent data or transport records.

The initial pruning also excluded hash and convnullcomb/convisnull.
These are needed by the historical GEN build that links the full
CCEVAL instead of CCEVALGEN; they have been restored. The initial
KPCODE differential mismatch was the embedded input filename, not
an instruction difference. The final regression passes the same
input path to both producers.

## Static native DXR image plus BSS (36-bit words)

| Phase | v63m | v63n | Delta |
| --- | ---: | ---: | ---: |
| KCC | 6300 | 6300 | 0 |
| KCPP | 32198 | 32198 | 0 |
| KPARSE | 64508 | 64210 | -298 |
| KGEN | 73104 | 71778 | -1326 |
| KOPT | 29074 | 29050 | -24 |
| Total | 205184 | 203536 | -1648 |

KGEN has saved 7170 words since v62j (78948), approximately 9.08%.
KGEN still exceeds 65536 by 6242 words; KPARSE has 1326 words of
static headroom. These are not available guest heap/stack budgets.
The total is 149 words below the v62j aggregate 203685 words.

## Validation

- All five native DXRs build and link.
- Actual compact phase differential: 124/124 comparisons identical
  for KPT7, KIR2, KPCODEC and final assembly. PDP-6 and KI10,
  optimized/unoptimized, compiler source units and semantic fixtures.
- Twelve generated program executions on PDP-6 passed.
- Historical integrated/split compiler gate: 80/80 cases passed.
- Three pre-existing native build notes remain: unused module_loop
  label and mainname in CC, unused k in CCKIRREAD. The stale
  attralignval prototype in CCLEX was removed.
- Full native compiler execution, peak dynamic RAM and actual
  compilation speed remain unmeasured.

Evidence: HOME/tmp/kcc-phase-prune-v63n.WDEXMl (native-final.log,
test-final.log, phase-final.log, stage.log, local.tar.gz).
Archive SHA256:
892f5326af72df665ea466e6b148ce05e9c1feb56ebc49f1149bc2377e95b756.
The archive is staged only; installed bootstrap unchanged.

## Next relocation survey

Measured native function spans by exporting temporary aliases in
the generated assembly and reassembling. The text/data of both
surveyed objects were checked against the original objects and
are byte-identical. Spans are gross function words, not predicted
net phase savings.

| Routine | Words |
| --- | ---: |
| fn_direct_call_no_scrreg | 104 |
| fn_addr_input | 39 |
| fn_dimode_direct_expr | 117 |
| fn_needs_scrreg | 469 |
| Scratch-register analysis subtotal | 729 |
| fn_dimode_simple_divisor | 186 |
| fn_dimode_divmod_count | 165 |
| Division-count analysis subtotal | 351 |
| Total function-wide analysis | 1080 |
| indref | 126 |
| indfindref | 75 |
| indbodywrites | 142 |
| indbodyhazards | 169 |
| indloopmatch | 230 |
| indscan | 97 |
| fn_has_indloop | 15 |
| Induction analysis subtotal | 854 |
| stmtends_v32 | 41 |
| labchk | 127 |

Function-wide analysis can be performed after bindopt and before
KIR serialization. It needs finalized ABI facts, symbol flags,
type sizes and the typed tree; it does not allocate physical ACs.
Transport bounded summaries, keeping the actual register choice
in KGEN. Verify behavior on function-local statics, VLA, direct
ABI calls, wide operations and noopt. KPARSE currently has only
1326 words of static headroom; moving both analysis groups would
overrun that before accounting for transport, stack and heap.
More parser capacity or smaller shared analysis is required.
Induction eligibility should reuse existing parser tree analysis
where possible. Switch dispatch and static initializer lowering
remain promising KGEN-to-KOPT targets.

DAIMOS kernel sources were not changed by this task.
