# DSH shared native frame experiment V300

Private size research from exact V299 commit603ebc8e, GCC minimal
native71 PDP-6, KCORE excluded. RAM first, target peak<=12288.

## Design

72 matched GCC BLT frame entry/exit pairs: 16 four-register,16
five-register,14 six-register,26 seven-register (AC16 saved
separately before AC10..15). One four-register pair is in a stripped
module, leaving71 retained pairs. Entry uses MOVE AC0,[n,,n] and
JSP AC7,shared; exit uses MOVE AC7,[n,,n] and JRST shared. Helpers
use volatile AC0/6/7; caller register arguments1..4 and return
registers unchanged. Entry adjusts the full stack pointer before
saving exactly the original slots; exit reconstructs original SP
in AC6, restores registers and publishes SP before POPJ. No extra
stack words, no new calling ABI. Extra instruction execution cost.

Prototype is restricted to matched contiguous compiler sequences
with matching entry/exit layout and non-skipping predecessor.
Explicit closed ordinary C contract: no inline ASM, arbitrary
interior entry, code-address arithmetic, self modification or
required asynchronous inspection of intermediate register state.
No universal CFG, flags, interrupt, unwind or debug qualification.
Original C and toolchain unchanged; private source rewrite only.
Future compiler implementation requires normal Policy qualification.

## Size and test evidence

| Image | Words | BSS | Initial VM | Reserve |
| --- | ---: | ---: | ---: | ---: |
| V299 exact |11107|1164|13311|951|
| V300 exit only |10934|1164|13138|951|
| V300 both |10763|1164|12967|951|
| V300 retuned |10763|1508|13311|1295|

Exit gross242 site words,29 helper words, actual net173. Both
412 gross (including stripped module),54 helper words, actual net344.
Fold plan25/57 to25/53. All literal/strip/fold costs included in
DXR measurements. Initial scanner mixed decimal AC endpoints with
octal source spellings, selected zero sites; corrected before sizing.
Independent replay of frozen input hashes and reassembled compiler
objects reproduces base, exit, both DXRs byte-identically.

Reuse V132 sentinel caller, original fixture and four shapes
(4..7 preserved registers). All8 base/shared SIMH/AAP runs PASS,
including full36-bit SP and callee-saved AC checks. Testkit58ade48.
AAP whole-fixture steps151->159 original,193->225 four-shape;
not whole-shell timing or proof of all intermediate flags.

Existing V277/V244 observer rebound to exact DXR. V245 distinct and
repeated pressure both11 PASS at fixed951 reserve: BRK14173/live861/
VM14336/SP13020 unchanged vs V299. Retune1295 reserve (same initial
13311/floor13312), both independent cases11 PASS, BRK13828/live516/
VM14336/SP13020;879 heap returns each, no invalid diagnostics in
any of four runs. Raw peak345 below V299,506 below V287; remaining
1540 raw words to12KW. Actual assigned VM still14KW; next13KW
boundary516 raw words away. No full release/physical matrix.

## Identity

Research scripts, input binding, helpers, candidate/site/pressure
SQLite tables in daimos-tools/research/p10super-v300/. V300 both
DXR SHA256 4fd35858dc884d2e261b0043a90e1d61a1bbb65ecb76d073a8e894eabd62160e.
Retuned DXR SHA256
5389e65ae8a9e69a14506cd9d2bac7bd9a3eff91638aa913f6ea660e4c3497aa.
Testkit tests/validation/daimos-dsh-shared-frames-20261210-v300.sh.
Evidence HOME/tmp/p10super-dsh-frame-20261210-v300.tLPdQQ and
HOME/tmp/dsh-shared-frames-v300.VfKUdz. No production integration,
compiler/assembler/kernel changes, new verifier, or installation.
Next investigate non-BLT fixed-slot and pure PUSH/POP frames,
register liveness and other systematic size costs; measure runtime
before a general toolchain change.
