# GCC extended execution acceptance and full-sweep freeze

Date: 2026-12-01.

## Host linker recovery

The historical standalone P10X implementation was unavailable. The
authoritative integrated host tools are DAIMOS/tools/host; the capability
was restored there using the documented contract in
KL10B-EXTENDED-EXECUTION-20261124-V56O.MD.

DOBJ2 retains the distinct format-2 magic and relocation kinds 5 and 6.
ADDR30 relocation preserves the high selector/control bits and checks
signed addends and the resulting 30-bit address. Relocation overlap
validation uses a transient two-bit-per-word bitmap. DARC preserves the
object version and objdump identifies DOBJ2.

The host --extended TEXT DATA BSS mode places disjoint, fixed ranges
in nonzero hardware sections and emits the sparse P10X1 header, TEXT
and DATA payloads and implicit zero BSS. Existing object buffers are
relocated in place; virtual gaps do not allocate dense storage.
Relative 18-bit relocations require the same hardware section.
Legacy DXR/XIP linking and folding reject DOBJ2; extended linking
rejects DOBJ3 and incompatible legacy options. Existing DOBJ1 and
DOBJ3 behavior is retained. No native tool, DAIMOS kernel, guest image
or legacy DXR format change is involved.

Implementation: DAIMOS c0fd9d07.

## Compiler defect

The exact16 O2 extended regression timed out because the generic
caller-save slot setup used C-byte displacements where PDP-10 RTL
adjust_address_nv requires words. After a paired DMOVEM of AC6/AC7
at -1(SP), restoring AC7 used 3(SP) instead of 0(SP).
setup_save_areas now uses k rather than k * UNITS_PER_WORD on PDP-10.
The efficient paired save remains enabled.

Implementation: GCC fb6aba46.

## Acceptance

- 27/27 focused suites passed staged and installed, including all
  19 registered GCC global suites.
- 105 SIMH and 105 KLH10 extended execution observations passed.
  All 20 exact16 profiles passed on each emulator.
- 32 local wide-integer observations passed.
- 244 adjacent guard cells retain outcomes (208 pass, 36 compile_only);
  all assembly hashes match before, staged and installed.
- All 148 measured image/BSS pairs are unchanged.
- Reference local DXR output is byte-identical.
- DOBJ1/DOBJ3, XIP, archive and malformed-object checks pass.
  Host-only checks were rerun with the correct integrated source root
  and without a target COMPILER_PATH contaminating the host compiler.
- Clean GCC build and installation completed. Inventory and script
  ownership audits pass.

## Frozen validation inputs

Testkit input revision 2473fd51; evidence commit d4cd2e13 adds
manifests and the error ledger without changing matrix selection.
The admission dry run selects 92,611 GCC cells across 44 profiles
without missing-source or profile-kind errors.

Manifests in pdp10-testkit/manifests:

- PDP10-GCC-P10X-ACCEPTANCE-20261201-v1.tsv
- PDP10-GCC-CALLER-SAVE-GUARDS-20261201-v1.tsv
- PDP10-GCC-SWEEP-FREEZE-20261201-v1.tsv

The freeze inventory records 77 installed file hashes, source revisions,
matrix hashes and exact selection. Verify these inputs before the sweep.

Run the fresh full GCC sweep with:

```sh
cd "$HOME/git/pdp10-testkit"
export TMPDIR=${TMPDIR:-$HOME/tmp}
./run-tests.sh --compiler gcc --family all --cpu all --opt all \
    --out-dir "$TMPDIR/gcc-full-sweep-20261201-v1" -j8
```

Use the same output directory to resume a partially completed run.
No full sweep has yet been executed for this freeze.

Raw logs, prior host binaries and pre-installation GCC backup:
$HOME/tmp/p10x-recovery-v1.hvULZw.

The historical 1317-key failure reconciliation remains cumulative
evidence. The accepted existing suites do not establish complete C99
conformance, unrestricted extended execution, huge-model support,
raw Unicode input, peak RAM or execution speed. Further feature and
optimization work is deferred until the full-sweep results are known.
