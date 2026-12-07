# PDP-6 GCC DIV literal alternative correction (v240)

*DIV alternative 2 has a DI dividend/result pair but an SI divisor.
The old template div %0,[%D2] printed a double-word literal. DIV reads
only its first word; positive constants become zero and negative
constants become minus one. Actual generated code 184/alternative 2
and real compiler output_asm_insn reproduce the wrong pool. Change
only %D2 to %2. Six distinct divisors (three positive, three negative)
produce twelve old pool words and six corrected pool words per profile.
18 output words per old/new base/PDP6 71-bit profile, exact instruction
fields, RH18 relocation and pool values. Seed assembly unchanged.
71-bit guard unchanged; 72-bit profile excludes the pattern.

Use the actual emitted instructions in an independently linked guest
harness, three AC pairs and seven signed quotient/remainder contexts.
AAP and SIMH: four positive guest runs, 504 result checks (also AC0
preservation), 24 old-negative runs for each divisor/profile/model,
all reject at the first incorrect result. These are synthetic emitter
regressions. A small ordinary C wide division/modulus experiment used
runtime calls, not the defective static alternative; no natural C
failure or RTL reachability claim. No assembler/emulator workaround.

252 isolated successful DIV intervals at the resolved literal offsets,
independent signed integer results and v213 pulse predictor; direct
core fixed component 12991 from the bound historical table. Repeated
samples exact. No exceptional timing/flag guarantee. All 924 prior
natural source outputs byte-identical; independent artifact audit exact.
64 compiler profile states and 563 generated rows unchanged. Only MD
code 184 and generated insn-output.c differ. Other generated files and
retained archive/tool bytes unchanged; archives not yet rebuilt by v240.
Private compiler SHA256: dec12b5071f2c3def59b4f4c5b907a55a95c7b36e203aa1546e474d87d3f7507.

The first exploratory probe printed a literal template directly; the
accepted regression instead uses the actual generated template table.
A shell brace-expansion attempt for py_compile was rejected; explicit
paths pass. The previous 259 static output witnesses and 2262 observed
bounded forms remain historical pending rebind to v240. Of 118 prior
unwitnessed paths, one now has a new synthetic DIV witness; no integrated
promotion until current compiler binding. Special movement, EXCH and
other multiply/divide contexts remain open. Live DAS/DSH source drift
recorded separately; retained V8 host tools and KCC isolation unchanged.
No production install, commit or final source/deployment acceptance.

Registered tests: tools/test-gcc-pdp6-div-literal-v240.py and
tools/audit-gcc-pdp6-div-literal-natural-v240.py.
Private work: /home/theseus/tmp/gcc-special-arith-v240.39gdPGcf.
Manifest: PDP6-GCC-DIV-LITERAL-FINAL-20261206-V240.json.
SHA256: dec8fb1393607b98e5412d02bdbc58766ba18177709de282c4c8b685738944fe.
source_complete=false, deployment_ready=false.
