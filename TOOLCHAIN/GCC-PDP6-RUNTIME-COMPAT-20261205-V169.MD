# GCC PDP-6 runtime compatibility and termination (G4c3a, v169)

## Execution

All four libgcc architecture/integer-ABI profiles run on both
AAP and SIMH PDP-6. Actual archive bytes, extracted members,
independent complete DXR headers/images/load maps and symbol
maps are verified. No later CPU qualification is inferred.

For each profile:
- 18 checked overflow cases: nine 36-bit and nine wide integer
  cases (add/sub at both signed boundaries, three multiply
  overflows, minimum negation and absolute value).
- One direct abort control.
- One local pointer table batch (268 endpoint witnesses).
- One __gcc_bcmp / __clear_cache helper program from v32,
  compiled with the current selected profile.
- One direct __main no-op test checking result registers,
  callee-save registers and stack pointer.

88 links, 176 guest runs, 76 terminal links (72 overflow cases
plus four direct abort controls), 2144 executed table witnesses.
The terminal fixture sets a marker before calling the helper;
the CRT retains exit status 1 only when the helper does not
return. An unexpected return sets status 2. Both emulators
must stop with the expected marker and status. The independently
replayed terminal images have exactly two HALT encodings,
one in the CRT and the other at the actual archive abort export.
The return-path arithmetic tests of v167 remain complementary.

## Local tables and compatibility contracts

The v32 independent affine-interval oracle checks all five local
BADL tables (6, 7, 8, 9 and 18 bits), for each of the four current
archives. For canonical local pointers with I=X=0, 134 intervals
cover 50855839 slot/word-difference combinations per profile.
Every interval endpoint is checked numerically and executed.
The count of combinations is analytic coverage, not an execution
count. Invalid pointer encodings are outside this domain.

Seven further member objects per profile have explicit structural
contracts, with no archive references to their exports:
- Four extended BADX table members (five exports), outside
  PDP-6 local addressing; data-only format and alias checked.
- The 256-byte __clz_tab table equals independent bit lengths.
- __CTOR_LIST__/__DTOR_LIST__ have the expected empty-list
  BSS layout (two words each), not hosted C++ initialization.
- __udiv_w_sdiv is the no-sdiv_qrnnd dummy returning zero;
  this is not a supported unsigned division implementation.

No extended pointer arithmetic or dummy divider functionality
is claimed. Compatibility and data classification is distinct
from direct execution. __clear_cache is a no-op in this target;
__main has no hosted constructor functionality.

## Cumulative bounded status

All 220 libgcc instances have every exported name accounted for
by v167/v168/v169 evidence or explicit compatibility/data scope.
Three native-only optional conversion objects were covered by
v168. Thus 223/263 member instances and 122/150 distinct byte
identities have no remaining export dispositions in this ledger.
These counts combine executed, structurally checked and explicitly
excluded contracts, and are not direct-execution coverage counts.

The remaining 40 optional-library instances (28 distinct byte
identities) require core libc/string/byte and ctype semantics,
heap, math/errno, stdio v1/v2/v3 and native console adapter checks.
G4 remains open; G2 parent and G5-G7 remain open.

Two audit-only passes regenerate the oracle sources, validate
the exact link/image/map and retained emulator result logs, and
produce byte-identical manifests matching the execution manifest.
This is not a repeat of all guest executions. No implementation
changes, production installation or commit. DAS size deferred.
source_complete=false, deployment_ready=false.

Replay:
  tools/test-gcc-pdp6-runtime-compat-v169.py
  --git-root HOME/git
  --prefix HOME/tmp/gcc-task-g3-darc-index-v163.cOw3KFE6/prefix-v163
  --work NEW_DIRECTORY --output NEW_MANIFEST
Audit existing work with --audit and a new output path.

Evidence: HOME/tmp/gcc-task-g4-compat-v169.vwf6PNtf.
Manifest: PDP6-GCC-RUNTIME-COMPAT-20261205-V169.json.
SHA256: ebac747a0fb9e8622c2e5909fc54c4ef27b6f83eabcc14390d9a89292c78a980.
