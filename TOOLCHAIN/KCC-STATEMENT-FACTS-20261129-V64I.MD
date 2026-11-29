# Native KCC v64i: statement facts and parser function ownership

Compiler 2b90c2e, parent 9530a76 (v64i1 ownership fix),
previous baseline 77deb92 (v64h). DAIMOS-testkit fc359d2;
PDP10-testkit 7eaeaf65.

KPARSE reuses CCBIND's label analysis to annotate statement
subtrees and list suffixes with NF_LABEL_V64I (0100000),
and unconditional exits with NF_END_V64I (0200000). Two
iterative scans per flat statement list identify the last
labeled element and mark the appropriate suffixes. No
additional node storage or wire words, and no recursion
along a flat list. Nested statement trees still recurse.
KGEN consumes the facts instead of recursively searching
the statement tree. Integrated KCC retains its local checks.
KIR5 changes flag semantics, not record size. Both malformed
flag placements and incompatible KIR versions are rejected.
KPTB and KPCODED unchanged.

## Correctness

A goto into the nonselected branch of a constant IF can
make the subsequent return reachable. Old stmtends_v32
could delete that return. Reproduced on PDP-6, old exit 1;
corrected focused fixture passes both modes. The termination
proof now refuses a constant IF containing labels, and
does not infer termination from a wide condition.

The original split parser failed repeated label names in
different functions. The old KPARSE function loop omitted
the local-symbol cleanup normally done by integrated
gencode. v64i1 restores ownership cleanup after successful
KIR serialization: vlaclear_v12, ridlsym(NULL), cleanlabs.
This releases function-local symbols and metadata and
allows label recycling only after all references are written.
The focused fixture repeats label names across functions;
a separate VLA regression exercises multiple functions and
repeated calls. Both pass optimized/unoptimized PDP-6 runs.

## Measured static image plus BSS (36-bit words)

| Phase | v64h | v64i | Delta |
| --- | ---: | ---: | ---: |
| KCC | 6300 | 6300 | 0 |
| KCPP | 33681 | 33681 | 0 |
| KPARSE | 60822 | 60910 | +88 |
| KGEN | 69968 | 69830 | -138 |
| KOPT | 29257 | 29257 | 0 |
| Total | 200028 | 199978 | -50 |

Initial annotation build: KPARSE 60898, KGEN 69830.
Ownership correction adds 12 parser words; dynamic memory
savings not quantified. KCC, KCPP and KOPT are byte-identical.
KPARSE has 4626 words to the 64K combined limit and 530 to
the 60K static ceiling. KGEN remains 8390 above the latter.
Intermediate growth permission from v64h remains in force.

## Validation

132 KPT/KIR comparisons against the ownership-corrected
KIR4 baseline (9530a76), 22100 label facts and 14416 exit
facts. 129 backend pairs byte-identical; two PCODE-only
changes, one assembly change in CCGEN (compare immediate
and skip/load sequences). 131 assemblies identical.
12 corpus PDP-6 runs, two focused label/control-flow runs,
two cross-function VLA runs, 80-case phase gate passed.
All five native images link. Two malformed flags and two
mixed versions rejected. The first fixture exposed the
baseline label-scope bug; fixed ownership before rerunning.

Evidence HOME/tmp/kcc-stmtfacts-v64i.JfEOtj
(native.log, native-cleanup.log, label-old.log,
test-cleanup.log, phase-final.log, vla-regression.log).
Corpus HOME/tmp/kcc-stmtfacts-v64i.ph_3y8vj.
Staged local.tar.gz SHA256:
d5b27e0af2e820daa8d2e5bf29b65a589db3b4c5fc8f8a332d83e5bf37e480b4.
Installed bootstrap unchanged. Peak runtime RAM, speed and
complete native compilation under DAIMOS remain unmeasured.

## Possible KCC + KCPP merger (assessment only)

runtime/daimos-driver.c RUNs KCPP and WAITs, then EXECs
KPARSE. Later phases EXEC each other. Integrating the driver
with KCPP would avoid the first parent/child residency and
RUN/WAIT, allowing one four-image destructive EXEC chain.
Current separate images sum to 39981 static words, well
below 57344. A merged footprint has not been built or
measured; shared runtime/startup and removal of duplicate
argument processing and launch machinery should reduce it.
Keep logical preprocessing modular and a standalone KPT
output mode. Preserve public command syntax, propagate
target/dialect and optimization flags, and retain temporary
file cleanup/error status. Measure destructive EXEC peak
physical memory under DAIMOS, not just linked image size.
No merger source changes made. KPT boundary remains.
Next semantic candidate: induction recognition; physical
register allocation stays in KGEN.
