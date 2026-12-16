# Modern GCC PDP-10 port

## Baseline and ownership

The port target is upstream GCC 16.2 (releases/gcc-16.2.0,
78d4ac73dd391005b895a6148cd9831e28e1208b), available in the local
upstream GCC mirror. GCC 4.7 is not a required intermediate step.
Both 4.7.4 and 16.2 contain power-of-two storage-unit assumptions
which must be addressed for the PDP-10.

| Branch in pdp10-gcc | Responsibility |
| --- | --- |
| master | Production GCC 3.2 and independent compiler fixes |
| consolidation | Qualified reference for existing PDP-10 semantics |
| modern-port (planned) | Direct port based on the upstream release |

Do not merge the legacy compiler tree wholesale into modern GCC.
Keep the upstream build system and testsuite. Reuse algorithms, ABI
contracts, runtime implementations and independent test oracles where
appropriate, rather than transplanting the old generic GCC changes.
The legacy cleanup is demand-driven: only continue it when a concrete
porting or production-correctness need justifies the work.

Native hosts: Charybdis, Basilisk and Android; Kerberos is excluded.
Use isolated source/build trees and prefixes, and do not replace the
production compiler before full qualification and approval.

## Technical feasibility gates

1. Establish the data model: BITS_PER_UNIT=9, BITS_PER_WORD=36,
   UNITS_PER_WORD=4, C integer precision, alignment, array strides,
   packed fields, native 71-bit arithmetic in 72-bit storage and the
   raw72 ABI. Distinguish abstract C storage units from physical word
   addresses. Prove layout and constant folding before relying on
   generated code.
2. Establish 36-bit pointer representation, null and conversions,
   word and byte-pointer arithmetic, exact-width fields, local and
   extended addresses. Check GIMPLE POINTER_PLUS_EXPR, alias analysis,
   alignment, object-size analysis and RTL address legitimacy.
   Preserve valid source programs and the existing ABI.
3. Establish scalar integer instructions, calls, return values, stack,
   register constraints, reload/LRA and the freestanding runtime.
   Begin with a deliberately small common instruction subset. Extend
   CPU coverage without regressing PDP-6/Type 166 legality.
4. Implement target floating encode/decode and DEC rounding behavior
   for single and double precision. Verify arithmetic, boundary
   behavior, conversion, initialization and target words.
5. Expand optimizer, library, ABI and CPU qualification. Compare
   resident target words, peak stack words and execution costs with
   qualified GCC 3.2 and KCC. RAM consumption is the primary
   optimization objective; execution speed is nearly as important.

These are gates for development, not evidence that the port exists.

A concrete non-octet problem is the round-up expression in GCC 16.2
gcc/stor-layout.cc (bitfield representative construction):

    bitsize = (bitsize + BITS_PER_UNIT - 1) & ~(BITS_PER_UNIT - 1);

The same expression exists in GCC 4.7.4 gcc/stor-layout.c.
It requires a power-of-two unit size and is invalid for nine.
Audit all related rounding, alignment and bit-mask assumptions.
Do not globally disable affected passes or change the C byte width
as a workaround. Keep necessary generic compiler fixes small and
target-independent, with tests for ordinary octet targets as well.

## Target interfaces

The upstream 16.2 config.sub recognizes pdp10-dec-none, but GCC has
no PDP-10 backend. Use the actual 16.2 target interface, not the
obsolete GCC 3.2 interface:

| Responsibility | Candidate upstream interface |
| --- | --- |
| Options and modes | target .opt and -modes.def |
| Floating representation | struct real_format, encode/decode, RESET_FLOAT_FORMAT |
| Addresses | TARGET_LEGITIMATE_ADDRESS_P, TARGET_LEGITIMIZE_ADDRESS |
| Pointer/address spaces | TARGET_ADDR_SPACE_POINTER_MODE, ADDRESS_MODE, CONVERT |
| Integer precision | wide_int, fractional/partial modes, TARGET_BITINT_TYPE_INFO where relevant |
| Calls and results | TARGET_FUNCTION_ARG, TARGET_FUNCTION_ARG_ADVANCE, TARGET_FUNCTION_VALUE |
| Register allocation | TARGET_LRA_P and machine constraints |
| Builtins | TARGET_INIT_BUILTINS, TARGET_EXPAND_BUILTIN |
| Assembler output | TARGET_ASM_INTEGER, TARGET_PRINT_OPERAND, TARGET_PRINT_OPERAND_ADDRESS |
| Optimization cost | TARGET_RTX_COSTS, TARGET_ADDRESS_COST |

GCC 16.2 PDP-11 is a useful architectural example for separated
machine descriptions, constraints, options and target-owned floating
formats, not a PDP-10 data representation. AVR demonstrates
named address-space conversion. The PDP-10's pointee-type-dependent
pointer encodings and 71-bit arithmetic must be proven separately.
_BitInt support, named address spaces and LRA are candidates, not
automatic replacements for the existing ABI or allocator rules.

Host requirements include a C++14-capable bootstrap/compiler host,
GMP, MPFR and MPC. Charybdis has gmp-dev; mpfr-dev and mpc1-dev
are available but were not installed during the legacy cleanup.
The header probe failed at mpfr.h. Check dependencies on each host.
No modern cross compiler has yet been built.

## GCC testsuite and pdp10-testkit

Retain the complete upstream GCC 16.2 DejaGnu testsuite, including
gcc.dg, gcc.c-torture, and the target-specific tests. Run portable
upstream tests on the new target, respecting language, library and
target capability requirements. Never treat missing runtime support
as successful execution.

pdp10-testkit remains the canonical owner of DAIMOS-independent
PDP-10 compiler, assembler and CPU regression sources. Its existing
COMPILER_MATRIX.tsv, SPECIAL_TESTS.tsv, diagnostic oracles and
strict result policy are authoritative. DAIMOS operating-system
tests remain in daimos-testkit. There is no second manually maintained
copy of the PDP-10 tests.

The testkit gcc-consolidation checkout inspected for this design
contains 2740 registered matrix source rows: 1354 semantic, 1044
codegen, 105 ISA, 120 negative and 117 TODO sources. All source
paths exist. There are also 1416 special-test entries. These are
inventory counts, not counts of eligible GCC 16 tests or passes.
The matrix has 48 GCC profile columns; respect each active cell,
rather than treating a source file as universally supported.

### Upstream DejaGnu is the primary compiler harness

Use the original GCC 16.2 testsuite directly. Attach the emulator at
the DejaGnu target-board level, not in pdp10.exp or in individual test
sources. This must work for eligible gcc.dg, gcc.c-torture and other
upstream tests as well as future gcc.target/pdp10 regressions.
The existing pdp10-testkit integration is supplemental, not a
prerequisite for running the original GCC suite. See the upstream
GCC simulator testing guide: https://gcc.gnu.org/simtest-howto.html.

Provide separate board descriptions for CPU/emulator combinations
where the architectural capabilities differ. Start with SIMH and
the conservative PDP-6 target; reuse the same execution interface
for AAP and other already supported P10RUN backends. Board names
are functional names, not implementation revisions.

### Shared DejaGnu integration

Use standard DejaGnu directives and a small target driver. Keep
the adapter and any additional reusable tests in pdp10-testkit.
Generate a disposable target testsuite view at
gcc/testsuite/gcc.target/pdp10 from a pinned testkit checkout,
with pdp10.exp and per-test dg directives. The target driver
uses gcc-dg.exp and the ordinary dg-init, dg-runtest and dg-finish
mechanism. This follows the GCC 16.2 PDP-11 and AVR target drivers.

An illustrative self-contained semantic test can use:

    /* { dg-do run } */
    /* { dg-options "-O2" } */

Actual selection must derive from the existing matrix and target
capability policy, not from hard-coded duplicate lists or the example.
The generated view is disposable; source, directives, source hashes,
compiler/profile mapping and expected outcomes must be reproducible.
Use unique relative-path-based identities, retain source locations for
diagnostics and preserve applicable copyright and licence notices.
Review imported upstream cases against the matching current upstream
tests rather than duplicating them. Do not claim permission to submit
testkit sources upstream without reviewing their provenance and licence.

| Testkit class | DejaGnu mapping |
| --- | --- |
| C semantic regression | dg-do run, with existing startup and assertions |
| Compile/ICE regression | dg-do compile (or assemble when assembly is required) |
| Target codegen | dg-do compile and scan-assembler/scan-assembler-not, where equivalent |
| Negative/diagnostic | dg-error/dg-warning with reviewed expected locations and messages |
| Object/link/relocation oracle | dg-do assemble/link plus existing oracle, when applicable |
| ISA/emulator/performance/special suite | Keep canonical testkit runner; integrate only where semantics are identical |

Do not reduce detailed codegen/ISA/relocation checks to a successful
compile or a superficial scan. Reuse existing oracles, and keep
independent multi-emulator and performance comparisons in testkit.
The exact GCC profile/CPU/ABI/optimization mapping must be reviewed:
start with supported O0/O1/O2/Os cells and explicit board settings.
Use effective-target predicates for real capability differences.
Do not mass-mark legacy failures as XFAIL or silently disable tests.
Any expected failure needs a documented reason and scope.

### Execution adapter

In GCC 16.2 gcc-dg-test-1, dg-do compile produces assembly,
assemble produces an object, and link/run produce an executable.
The ordinary gcc_target_compile path must select the compiler under
test, never the installed production GCC.

Implement a DejaGnu board/target execution bridge using DAS, DLINK
and the existing P10RUN execution/report machinery. Qualify compiler
driver -c and link behavior and the startup/runtime selection first.
The target loader must execute the exact executable built by the
testsuite, or explicitly use a target-specific test path which
preserves the exact compiler-produced assembly/object and all inputs.
Do not silently recompile with another compiler. Current P10RUN main resolves compiler, assembler and linker,
compiles source inputs and links them before its common execution
phase. There is no direct prelinked-image option in the inspected
CLI. Separate the existing build and execution phases, and expose
a prelinked DXR execution entry point that also consumes the matching
link map. The execution path must not require or invoke a compiler,
assembler or linker. Reuse dxr_entry, DXR conversion, batch request
generation, simulator execution, result evaluation and reporting.
Retain existing source-based invocation and regression behavior.
Preserve the actual link/load address; post-link relocation is not
a substitute for linking at the correct address.

Connect this entry point to standard DejaGnu target execution using
the simulator/board hooks and translate verified guest termination
and output into the expected target result. No changes to the
portable upstream test sources are necessary just to attach the
emulator.

For freestanding runtime tests, reuse the testkit CRT and support
libraries selected by its existing policy. Existing testkit
semantic success requires __test_exit=0 and fail_id=0 or
semantic_fail_id=0 where exported. A host exit code alone is not
proof of guest success. Preserve abort, linker errors, timeouts,
unexpected halts and missing status as distinct outcomes. Translate
actual results to PASS, FAIL, UNSUPPORTED or UNRESOLVED as appropriate;
an unavailable emulator or setup failure is never PASS. Preserve
guest output, image/map provenance, compiler flags and reports.
Keep separate work directories under TMPDIR for parallel execution.

The intended standard entry point after implementation is:

    make check-gcc RUNTESTFLAGS="--target_board=pdp10-simh"

For focused upstream execution tests, for example:

    make check-gcc RUNTESTFLAGS="execute.exp --target_board=pdp10-simh"

Board names and options in these examples are proposed, not installed.
Use the pdp10.exp selector only when intentionally restricting a run
to PDP-10-specific tests.
Use SIMH for the initial board; add independent AAP and other
qualified backends without duplicating C tests or assertions.
Keep the ordinary upstream tests available independently of this
target driver.

### Acceptance of integration

Start with a small reviewed set covering compile-only, semantic
success, deliberate semantic failure, expected diagnostic, timeout,
missing tools and CPU/ABI gating. Compare the adapter's results
against the existing strict testkit runner using the identical
compiler, flags, source and runtime. Reuse existing policy and
oracles before adding new verification mechanisms. Expand only
after the outcome equivalence is demonstrated.

DejaGnu/runtest, Expect and Tcl were not found in the inspected
Charybdis PATH. Provision and verify them along with the compiler
host dependencies. No adapter, new GCC branch or DejaGnu run has
been implemented yet. The above is the selected design; the
existing testkit continues to run unchanged for GCC 3.2 and KCC.
