# PDP-6 GCC derived address provenance and RH18 boundary (v207)

## Scope

Evidence-only checkpoint on the exact v205a compiler, following
v206. No compiler, MD, ABI, runtime or installed tool change.
All source and tool identities from the previous ledger remain
bound to this compiler.

## Natural emission provenance

Trace output_bitfield_move, pdp10_expand_packed_word_store_at,
and pdp10_output_movsi on the complete main 844-cell regression.
Every generated assembly matches its qualified SHA256.
13232 final bitfield calls: 12560 ordinary, 672 nested memory,
64 actual nested-pointer reconstructions (36 loads, 28 stores).
The reconstruction address is MEM(MEM(PLUS(REG:14,INT:1)));
data registers are AC3, AC4 or AC6. No AC0-source reconstruction,
derived PLUS(MEM,CONST_INT) call or early crossing-word split
was observed. 65744 ordinary alternative-10 MOVSI calls occurred;
the local late crossing guard was not triggered. A late MOVSI
alternative count is not evidence that the crossing branch ran.

The 64 supplementary SCmode configurations and the new large
offset fixture are not part of this traced main corpus. No
claim of natural unreachability follows from the trace.

## Synthetic positive controls

Replay the prior v200b actual movsi injection (native71 PDP-6 O2)
with the current trace: 24 early splits, including derived
memory addresses, and 48 final field-output calls. Replay
the v185a direct emitter control: 42 derived reconstructions.
Both emitted assemblies are byte-identical to their qualified
originals. The retained original control artifacts are checked;
no new guest execution is claimed for these controls.
These controls establish observability, not natural production.

## Signed RH18 boundary

A natural C probe produced the signed displacement -0400000 for
the positive word offset 131072. This is not a defect: the local
RH18 relocation accepts bounded negative wrap, yielding the
same 18-bit effective address. The initial uninitialized large
object exceeded the DXR BSS extent limit; use initialized storage
in the final regression. No linker relaxation or workaround in
the compiler is required.

The new gcc-pdp6-large-local-offset-v207.c fixture contains one
131080-word initialized union and exercises constant word offsets
131071/131072/131073, byte offsets 524287/524288/524293,
initialized word and byte pointers, direct loads/stores and
preserving byte writes. Its independent oracle uses the runtime
base, raw 18-bit address and explicit selector/mask arithmetic.
All 16 base/PDP-6, native71/raw72, O0/O1/O2/Os configurations
independently link/replay and pass both models (32 guest runs).
The object fits in local memory. This establishes the tested
half-range boundary, not arbitrary address-space exhaustion
or every possible large displacement.

## Evidence and boundary

Compiler remains HOME/tmp/gcc-packed-sc-v205.BqNSuPN2/prefix-v205a.
New work: HOME/tmp/gcc-derived-provenance-v207.BSkyJcPn.
Manifest: pdp10-testkit/manifests/PDP6-GCC-DERIVED-PROVENANCE-FINAL-20261206-V207.json.
SHA256: 332dffdc0a19b36b5c21f3fd0ac8951724a38c0fbfda8c91fe2504e689a50003.

924 natural configurations / 1848 recorded guest results,
1536 retained transaction intervals; 24 previously qualified
synthetic configurations / 48 guest results remain bound.
Future candidates must also rebind the new 16-cell offset grid.

Remaining G2/G5 work: join instruction prices to emitted forms,
record explicit conservative fallbacks, consolidate the finite
source inventory including unobserved producers. G6 integrated
acceptance and G7 finalization remain open. No new compiler
defect established, runtime rebuild, RAM/speed claim, full
cross-CPU sweep, production installation or commit.
source_complete=false, deployment_ready=false.
