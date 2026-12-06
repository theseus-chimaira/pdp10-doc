# PDP-6 GCC packed integer pairs (v199b)

## Defect and repair

The packed coordinate recognizer rejected full-width DImode fields.
Generic lowering treated the mixed-stride packed integer field as
ordinary word storage, corrupting surrounding fields. The v198b
negative controls reproduce exit 1 / fail_id 3 in both integer ABIs
at O0 and O2 on AAP and SIMH.

In expr.c admit full-width nonextended DImode fields, including
memory-home parameters, volatile roots and mixed byte strides.
Reuse the existing v198b physical pair access helper, keeping the
actual register mode instead of forcing DFmode. Assignment conversion
uses the source type's signedness before slicing the physical words.
Local packed constructors use the same pair helper. The native71
redundant sign bit and raw72 payload are copied without arithmetic
normalization. DFmode and SCmode behavior remains unchanged.

The initial v199a experiment corrected the mixed-stride test but
failed the by-value parameter test because the parameter admission
guard still excluded DImode. v199b corrects that guard and retains
the existing DFmode conversion behavior. No late scratch workaround,
new runtime helper, ABI change or machine-description change.

## Qualification

Two new testkit fixtures cover signed and unsigned pairs, native71
and raw72, base/PDP-6, O0/O1/O2/Os. The 99-bit record test checks all
four physical byte origins, volatile and indirect indexing,
assignment results, self-assignment, neighboring copies, guard
preservation, and independently reconstructed raw storage words.
Known positive and negative literal encodings distinguish the two
integer ABIs. The second fixture checks local construction, signed
and unsigned narrowing-source conversion, named and continuous
packed roots, indirect access, and ordinary/volatile memory-home
parameters without changing the caller.

- 32 new configurations, 64 fresh AAP/SIMH guest passes.
- Four v198b controls, eight expected guest failures.
- 32 fixed function checks confirm exact word offsets and volatile
  final RTL reference counts: three for crossing and two for aligned.
- All 668 historical assemblies byte-identical; retain 1336 verified
  earlier guest results, including the 32 existing SCmode cells.
  Resolve retained evidence through the v198b/v197b/v196a manifests
  and verify the corresponding source, assembly, object, image,
  map and emulator-log hashes.
- All 20 runtime archives / 263 members source-rebuilt identically.
  72 G3 objects and six generated tables remain byte-identical.

## Boundary

Candidate: HOME/tmp/gcc-packed-di-v199.XueslEgu/prefix-v199b.
Manifest: pdp10-testkit/manifests/PDP6-GCC-PACKED-DI-FINAL-20261206-V199B.json.
SHA256: 9a92ff147599b42ffbaf2d0d6010d7270479e0344a0bdc6fab5977bebd01fadc.

Mixed-stride SCmode and other unqualified pair layouts, dynamic
volatile bus-level qualification, natural AC0 interference and
derived-address reachability remain open, together with the remaining
G2/G5-G7 coverage. No measured RAM/speed claim, production install,
commit or full cross-CPU sweep. DAS size deferred.
source_complete=false, deployment_ready=false.
