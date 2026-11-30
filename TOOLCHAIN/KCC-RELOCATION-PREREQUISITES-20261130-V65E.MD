# Relocation prerequisites and Unix pathname correction (v65e)

Date: 2026-11-30. KCC ec8d297, DAIMOS 445b65c9,
pdp10-testkit 079accca.

## Active toolchain

DAIMOS now owns the integrated host and native linker/object tools.
The v61q kind validation from retired daimos-tools was missing there.
Restore kinds 1..4 validation in the host reader and writer, native
parser and direct decoder. Native validation walks triples using the
existing header buffer, without allocating an additional relocation
array. The DAIMOS worktree was isolated at origin/main 7aeea845;
the user's dirty source checkout was not modified.

The active native DLINK already had the bounded RH18 wrap correction
(v1977). Do not duplicate it in the retired toolchain.

## Verification

- 58 integrated host consumer checks (including five old/new valid
  output controls); 28 invalid combinations accepted by baseline
  are rejected by candidate. Writer rejects invalid kinds before output.
- Native actual reader: 8/8 CPU/mode executions pass using test word-file
  I/O. Baseline fails the first unknown-kind test with guest status 1.
- KCC Unix filename parser: start scanning the final slash-delimited
  component. Dotted directory names, ./ and ../ are not filename
  extensions. The legacy module/extension parser is otherwise retained.
  Ten source path forms yield identical assembly and three missing-module
  cases reject. Five cases fail with the prior binary.
- 22/22 KCC standalone console transcript checks remain green.

## Installation and memory

Host-only KCC archive:
$TMPDIR/dobj-relocation-v65e.kILPufoI/install-v65e/local.tar.gz
SHA256 114b140b36e9c0c7b57f5c0073ba2999379db2d6ebaaeb08afa55280f0db60c5.
Installed KCC SHA256
d55ad969c7ca9bd12a59a5315fa3c8f6a314db9b6968c23abc8074d4fc8bda77.
Previous binary retained in install-v65e/previous/kcc.
Installed pathname regression passed.

The KCC fix is HOST_UNIX-only: no native compiler phase implementation
or executable changed. Native peak memory and actual 64K execution
are not remeasured. Native DOBJ parser has no new persistent data
or relocation-array allocation; native linked utility size and actual
DAIMOS guest tool execution are not measured here.

Integrated host tool candidates retained in candidate/. DARC and
P10SUPER are identical to the already installed binaries. Other
integrated binaries differ from the installed standalone builds;
they were not replaced pending consolidation and wider verification.
No native tool images installed.

## Full-word relocation boundary

The 44 historical KCC symbolic integer initializer cells remain
unresolved. Existing DOBJ1 and host DOBJ2 have distinct magic; do not
repurpose DOBJ2's address30 types for arithmetic under the same magic.
An explicit new relocation must preserve a 36-bit modular addend,
symbol identity and local target identity across folding and archives.
A fixed-base link can resolve such a word without a load fixup.
DAIMOS EXEC consumes fixed-origin images; the DXR conversion tools,
however, apply the current RH18 relocation bitmap when rebasing.
MRES1 supports two independent halfword fixups, not full-word carry.
Any relocatable extension must distinguish full-word addition and
preserve the existing compact maps for ordinary images.

The current host MRES packaging command also writes an auxiliary
DXR using the same linked objects. A blanket rejection of LH18
relative DXR output was investigated but not applied, because it
would reject existing MRES packaging. Resolve this output contract
with the format extension; no new encoding selected or implemented
in v65e. No KCC initializer syntax was enabled prematurely.

Historical matrix remains 484 unresolved KCC cells after v65d.
No original runtime-failure cohort replayed. Unsupported cells unchanged.
Evidence: $TMPDIR/dobj-relocation-v65e.kILPufoI/.
