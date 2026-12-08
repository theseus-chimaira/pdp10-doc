# DSH 10 KW initial milestone: evaluator and parser V102

Private minimal V100b-derived candidate, installed GCC V322/V325.
Compiler cc1 SHA256 de3b1fa515fba2cb970c81f70f114146caff54d8be6756fab378f320f58d7403.
No new handwritten ASM, public kernel ABI, resource limits or stack
reserve change. Production source and accepted V54 unchanged.

## Executor (V101b)

Publish command status at the common evaluator exit rather than a
separate wrapper around the tail-transition loop. All recursive child
calls still publish status before control flow examines it. Preserve
short-circuit, return/exit, pipeline and conditional status semantics.
Drop the duplicate status store after script evaluation.

Functions occupy a dense prefix of the four-slot table: no deletion
operation exists, new definitions fill the first empty slot, and
replacement publishes only after successful allocation and copy. A
single pointer walk returns an existing match or the first vacant
slot. Lookup-only callers check the name; definition callers can reuse
the insertion slot. Preserve the node budget, active-call replacement
refusal and allocation failure atomicity. Copy the already validated
plain counted name with the existing record copy/extent routines.
No change to the stored function descriptor representation.

Native actual-function fixtures GCC/KCC SIMH/AAP old/new 8/8 PASS,
including allocation refusal before first insertion, full table,
node budget, active definition refusal and 96 replacements. V101
intermediate variant also passed8/8. Selected V101b AAP whole-fixture
GCC378311->374210 (-1.084%), KCC439413->440950 (+0.350%);
includes oracle work, not whole-shell timing. Minor measured KCC cost
accepted for size and GCC improvement.

## Parser (V102)

The existing private resident pf63_parse dispatcher already ignores
its diagnostic pointer and always invokes the pinned overlay with
null diagnostics. Specialize that private parser only: omit the
unreachable diagnostic recording and clear function, remove unused
expected-token operands from internal expect helpers. Preserve all
return codes, argument count output, grammar, node reservation,
record layout, bounds and lexer diagnostics. General V95 parser with
full detailed diagnostics remains intact for callers that use them.
No removal of user-visible syntax error behavior. The optional
arg_used counter elimination was not selected.

Independent original-parser/lowering differential matrix with null
candidate diagnostic pointers: host166867 cases,32955 parsed,
59909 relocated subtrees,362773 negative checks, all PASS, for both
V95 control and V102. Actual V101b validator used. Native GCC SIMH/AAP
control and candidate PASS. Matched AAP whole-fixture instructions
2084587->2082514 (-0.099%). Original diagnostic API tested by earlier
full V95 matrix; this matrix checks the actual private dispatcher
contract, not hypothetical nonnull diagnostics on specialized parser.

## Size and runtime

| Private minimal | V100b | V102 |
|---|---:|---:|
| Executor TEXT | 4872 | 4821 |
| Parser TEXT | 1575 | 1477 |
| Parser window | 1578 | 1480 |
| Resident image octal | 016575 | 016512 |
| Resident BSS octal | 003401 | 003237 |
| Initial VM words | 10382 | 10233 |
| Observed logical VM at PS | 12288 | 11264 |

Initial net -149 words, seven below the user-selected10240-word
initial milestone, including unchanged1024-word stack and origin.
V54 initial12025 -> V10210233 (-1792). Both normal/STRIP layouts
same initial extent. STRIP removes no further objects. Guest PS
shows one fewer1024-word page, not a worst-case high-water proof.
Full178/178 each V91 GCC/KCC kernels,356/356 total, both CLEAN,
orderly HALT. Same matched kernel fixtures isolate userland changes.
Exact V100b executor/parser/dispatch controls reproduced. Source
rebuild and independent frozen-input replay match all four hashes.

Rejected libc experiments: lazy per-word sink initialization
(TEXT179->165), conservative remaining-count/signed sink
(TEXT179->169). Both passed native GCC/KCC SIMH/AAP8/8, but matched
GCC mixed-output AAP fixture1598055->1795182 (+12.335%) and
1598055->1747432 (+9.347%). KCC improved1874544->1751854 and
1725042; no selection because GCC hot-path performance regressed.
Old libc retained exactly. Other executor alternatives larger.

Normal DXR d498bf86a054f0d4695e3d2dd0adf075e120fd326384e2a368519804815e8899
Normal bundle b70ce3ac7db3e804b44d1cea31fd75ff210fce345f51982fd90aeb372eca3c8b
STRIP DXR 3efea0767ddad73006f921633075097dbb12a45b342fd7c76bd145c5bf83d7af
STRIP bundle 50c4336667afd084e97e8ccd69f6f097e8bb1b8c59f26402be168f4a2b1d432f

Testkit tests/experiments/daimos-dsh-executor-20261208-v101b.c,
daimos-dsh-function-test-20261208-v101.c and v101b.sh,
daimos-dsh-parser-compact-20261208-v102.c,
daimos-dsh-overlay-stage-20261208-v102.c,
daimos-dsh-parser-compact-test-20261208-v102.c/.sh,
daimos-dsh-size-link-20261208-v102.py,dsh-v102-replay-20261208.
Rejected sink fixtures daimos-libc-sink*20261208-v101*. Evidence
HOME/tmp/dsh-size-v101.kxi5bW,dsh-function-test-v101.O3DngM,
dsh-function-test-v101b.rjtBSV,dsh-sink-test-v101.CsIsk2,
dsh-sink-test-v101b.hPaODe,dsh-parser-compact-test-v102.ExknF5,
.jQZZCI,dsh-size-link-v102.j7eamuil,.1m7wkyxb,
dlink-strip-dsh-v76.h7ie_2ok,.i7bytg_9,
dsh-v102-replay.7iogdhxj,dlink-strip-dsh-v76.ffu0z1et,
edcore-dsh-live-v4-gcc-off.5461YX,kcc-off.4cB4az.

Initial size milestone achieved by qualified private minimal image.
Production integration, independent <=12 KW worst-case runtime gate,
standard/tape, pressure, no-reload observer and full compact native
KCC shell remain open. No stack reserve reduction. Long-term8 KW
requires further genuine RAM reduction. No installation or commit.
