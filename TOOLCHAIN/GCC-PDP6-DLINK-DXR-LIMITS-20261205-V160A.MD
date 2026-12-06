# GCC PDP-6 G3c3c2c: DXR image extent validation (v160a)

## Correctness

Host DLINK rejects a nonrepresentable 15-bit BSS count and a
fixed-base image plus BSS extending past the 18-bit address
space before opening the output. Native DLINK rejects an empty
stored image. Existing host empty-image rejection is preserved.

The final candidate retains large unmarked non-DAIMOS DXR2
images: the 0300000-word loader limit applies to native DLINK
and host mutable-compressible output, not ordinary host DXR2.
This preserves the existing DXRCHECK/DXRCONVERT interpretation
of the TEXT field for larger unmarked images. Maximum BSS is
077777; exclusive fixed-base extent endpoint is 01000000.
Host extended P10X output is unchanged.

## Qualification

120 host DXR boundary/policy cases, 30 old incorrect acceptances.
All accepted candidate images independently checked word-for-word
and with DXRCHECK. 33 XIP cases, four accepted, verify exact
04000-word raw output, 020 origin, 03760-word instruction limit,
entry, opcode restrictions and incompatible output options.
Native layout boundary checks use synthetic section counts;
small real file cases check flag combinations and empty images
in optimized/unoptimized builds and normal/short reads.

Previous paired UUO host and resident, PURE host and resident,
WORD36 host and resident, LH18, fold, absolute-map, DOBJ1/2/3,
driver, integration and XIP regressions pass. 80 positive archive
cases and 40 negative links pass. 1398 previous linked images,
72 GCC objects and 20 archive hashes unchanged.
Two byte-identical source-bound acceptance ledgers.
Host and native executable rebuilds byte-identical.

Native DLINK: 7050 image words (+3), BSS unchanged 2803,
estimated process 10877 including assumed 1024-word stack.

## Scope

G3c3c2c closes this bounded optional-output audit. The original
v160 host limit was too restrictive; v160a preserves large
legacy host output and all regression replays use v160a.
Native large-count tests exercise layout, not full-sized guest
file output. No booted-system or physical timing qualification.
G3c3d relocation producer/consumer inventory and G4-G7 open.
DAS size optimization deferred. No production install or commit.
source_complete=false, deployment_ready=false.

Evidence: HOME/tmp/gcc-task-g3-dxr-limits-v160.jTqwm7fd.
Ledger: PDP6-GCC-DLINK-DXR-LIMITS-REBASE-20261205-V160A.json.
SHA256: 5977f5aa74396b519aba11cd601fd94211c293f7f54e70a3c732b5308c4e84f8.
