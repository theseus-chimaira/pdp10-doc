# Native KCC v64r: streaming backend diagnostics and unused tables

Compiler f8c4706, parent 5917710. DAIMOS-testkit 62fc7a0.
KGEN and KOPT reuse KPARSE's streaming diagnostic formatter,
eliminating the old 2000-character message buffer and buffered
formatting machinery. Preserve the compiler-specific substitutions,
prefixes, severity accounting, integer/string formatting and
stdout/stderr routing. KOPT retains its unavailable-node message.
The non-debug backends store token names consecutively instead
of a pointer table; omit raw preprocessor token strings in both,
and the token precedence/type table in KOPT.
No KIR, KPT or KPCODED version change.

| Phase | v64q | v64r | Delta |
| --- | ---: | ---: | ---: |
| KCC/KCPP | 34952 | 34952 | 0 |
| KPARSE | 60921 | 60921 | 0 |
| KGEN | 67856 | 66176 | -1680 |
| KOPT | 31020 | 29353 | -1667 |
| Total distinct images | 194749 | 191402 | -3347 |

Image plus BSS in 36-bit words. KGEN needs another 4736 words
removed for 60K, or 8832 for 56K. The hard 64K address limit is
still exceeded by 640 words. Dynamic memory and speed are not
measured here.

Validation: 80 integrated/split compiler comparisons passed.
124 actual hosted split-phase KPT/KIR/assembly identities,
12 PDP-6 generated-program executions. Only 87 of 124 KPCODE
streams were byte-identical: the existing module-wide producer
symbol map uses raw pointer addresses as keys even after the
KIR graph is freed. Address reuse can change symbol numbering
without changing assembly. This is a separate lifetime and RAM
issue, not a successful raw-wire identity test. Scope the map
to external definitions in the next increment.
Both backend diagnostic fixtures match the old bounded messages
on host and pass the PDP-6 simulator test with mocked I/O and
3500-character messages. The first test attempts were blocked
by a missing legacy ctftab stub and a Python path-expression
error; both harness issues were fixed.

Evidence HOME/tmp/kcc-backend-diag-v64r.9p4gdv
(native.log, diag-GEN.log, diag-OPT.log, phase.log,
corpus-final.log, stage.log, local.tar.gz).
Native diagnostic evidence HOME/tmp/kcc-backend-diag-test-v64r.myir1k57
and HOME/tmp/kcc-backend-diag-test-v64r.mhl3n8di.
Archive SHA256:
4d6946218cf04784fa1badaa66e98d7cf7942a8ce6b71ded600ff61b5e3ec1a5.
Installed matched development bootstrap into PDP10_PREFIX;
all five DXRs matched staged files and passed dxrcheck.
Rollback HOME/tmp/kcc-bootstrap-before-v64r.kco64a/local.tar.gz.

## Refreshed native function survey

Temporary function aliases were added to assembly in HOME/tmp/
kcc-survey-v64r.lMPwzf. Reassembled DOBJ text/data and sizes
matched the baseline for 12 objects; CCCODE and CCREG did not
match and are excluded. Function spans are gross, include any
intervening literals, and are not predicted net savings.

Largest verified spans at v64q: gbinary 1756, readgraph 1605,
gincdec 1369, gassign 1309, gaddress 930, foldplus 904,
gboolop 899, gprimary 816, gccabi_direct_reg_args 757,
gizptr 736, gcall 653, optlab 627, garithop 584,
gcastr 550, findcse 534. The old buffered diagnostic group
was also large (edefarg 571, evsprintf 340 plus helpers and BSS).
Review shared arithmetic dispatch and repeated inc/dec paths.
Do not hide allocator-visible operations from the peepholer.
