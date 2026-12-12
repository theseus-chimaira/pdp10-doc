# PDP-6 GCC Phase G context gap closure, V520

The installed compiler remains V489, source commit
5c706d2ccbffec9c92a7ae10364e445cc937263b, cc1 SHA256
85ca282cf72c0f0b3c4f6e7b41f220090bb3a046111a4216bcce172c0cf81dd5.
No production source or installed tool changed.

## Exact machine-word cost gaps

V511 covers all 68 exact V508 words (nine ADDM and 59 HLLM,
158 occurrences). Reused V231 ordinary word probe and V1 timing
model: 9792 selected indexed/alias operand intervals, exact repeated
samples, five negative controls. Independent full AC and memory
guest oracles on both models: 6528 positive checks, 138 outcomes
including two expected negatives. All 1673 normalized natural-root
forms and 802618 instruction instances now have bounded cost joins.
This is not per-execution exact timing or physical hardware
calibration. Model scope remains the established executive-mode
single-bank fast-AC fixture and representative operand/EA classes.

## Halfword stack contexts

V512 completed its isolated elimination/printer operations but
failed while releasing the temporary GDB elimination table
(invalid void-pointer cast of free's return). V513 corrects the
harness. Actual eliminate_regs maps the original AP-minus-one
operand to hard SP with controlled offsets -3, -1 and +3, preserving
volatility. The ordinary seed assembly remains identical. These
are directed final-hard-register witnesses, not observations of
every original AP operand in an unconstrained reload pipeline.
All 48 original contexts map to 144 executable printer cases.
160 groups/320 model outcomes, including 16 negative groups,
8064 positive checks and 4032 watched intervals. Ordered data
and pointer-slot requests checked; scratch stack peak and write
counts checked, with 37440 scratch requests recorded. Not a claim
of a complete ordered instruction-fetch or scratch-cycle trace.

## Current generator reach

V514 reproduces the exact uninstrumented V489 relink before
building the emitter observer. All 1386 frozen TUs pass:
1374 exact assemblies and 12 presentation-only differences
with exact objects. 963173 observed generator events; 16 cells
differ from V429, all other event counters match. 88 natural
nonnull roots. V515 directed match/split/peephole host and guest
checks: 16 fresh model passes and retained guard exclusions.
V516 failed before execution due to incorrect shell quote
substitution in the build-log path; V518 corrects the harness
and passes all 16 normal/forced optab profiles, 64 model outcomes.
V517 actual untyped ABI and stack tests: 48 profiles, 96 model
passes, 80 observed nonnull generator 577 invocations. Union
104/104 generator roots, of which 103 apply to PDP-6; DFSC is
KI10-only, with two compile positives and four pre-KI10 rejects.

## Current scope and remaining work

V519 retains all 508 source obligations. The dynamic index now
contains 1516 bounded positive guest contexts and 1368 concrete
request contexts. The 68 exact cost gaps and 48 stack gaps from
V510 are closed within their finite domains. Fresh model outcomes
634 including 34 expected negatives. No source-complete,
full-context or release acceptance flags promoted. The 908
unchanged-object intermediate producer profiles remain historical:
identical object bytes and current emitter counts alone do not
prove intermediate producer equality. Remaining source-bound
producer/operand/EA/request/cost joins, G6 omission and stale
controls, G7 acceptance remain open. No KA10 transition and no
full PDP-6 guest sweep.

Manifest PDP6-GCC-PHASE-G-CONTEXT-GAP-CLOSURE-20261209-V520.json
SHA256 15b33df55c31d03ed13bb5a78ef221a40db9dfd3e80545dc9081a727ba920b0f.
Evidence HOME/tmp/gcc-phase-g-cost-v511.Cv8YeAHZ.
Testkit 1520 scripts, zero ownership issues.
