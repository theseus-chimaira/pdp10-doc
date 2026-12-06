# PDP-6 GCC Task F acceptance (F9, v120)

2026-12-04. Task F complete for the supported bare Type 166 target,
with canonical 62-bit D-format storage and architecture-specific
static runtime selection. Task G remains the source-completeness and
deployment gate. No production installation or physical hardware
qualification is claimed.

## Clean builds and installation

Two independent empty build directories, v118 and v119, used the
normal C-only build.sh procedure. v118 regenerated autotools sources;
v119 configured again from those sources after the driver correction.
Neither private destination inherited old GCC code, headers or libgcc.
Bootstrap DAS, DLINK, KCC, AAP and qualified Type166 SIMH were retained;
p10run was rebuilt from current source. Bootstrap platform and KCC
headers/runtime were restored after the initial isolated prefix omitted
them. This was an environment staging omission, not a guest code fix.

The four installed libgcc archives are byte-identical to their normal
build outputs and the qualified v114 archives. All installed GCC
freestanding archives and float.h likewise match v114. The final v119
cc1 has identical .text, .data and .data.rel.ro sections to v118;
.rodata differs only in nine configured path characters. This supports
using the earlier fresh v118 semantic tests alongside the final v119
link/driver acceptance and repeated composed workloads. No change to
the target arithmetic implementation or resident memory from F9.

## Correct compiler-runtime relocation

The first clean build exposed a previously hidden failure: a relocated
driver missing a selected libgcc variant could obtain that same variant
from the original configured installation through ordinary startfile
search. In gcc.c, use a dedicated libgcc_prefixes list on the strict
bare target. Select the active relocated/explicit GCC_EXEC_PREFIX root
or configured root, and preserve explicit -B overrides. Do not search
ordinary LIBRARY_PATH for compiler-owned libgcc. Other startfile search
is unchanged. Missing architecture/ABI variants must fail rather than
silently borrow another installation or variant. This is a deliberate
compiler-runtime ownership policy, not a general restriction on
application library search.

Final v119 static multilib regression: 12 real driver links, 24 guests,
4 MRES packages, 12 incompatible ABI rejections, 4 unsupported -r
rejections, 8 missing archive rejections (all four variants, with and
without LIBRARY_PATH), 8 explicit runtime override selections. All
pass. Relocated assembler/linker/cc1 and explicit -B tool selection
also pass. Both clean drivers pass 162 architecture/ABI selection and
assembly comparisons, 24 rejected option/phase combinations and 32
mixed base/native DF ABI guests. Five compiled ABI selection probes
pass. No new runtime dispatch or floating ABI tag.

## Focused semantic and cost acceptance

| Test | Clean stage | Result |
| --- | --- | --- |
| Constant representations/folding, PDP6/base/KA10 | v118 | 5988 each, zero failures |
| v77 fold/execute | v118 | 78 paired batches, 156 guests |
| v37 raw72 direct helpers | v118 | 272/272 batches, 8430 calls per backend |
| v37 raw72 compiled | v118 | 20/20 cells, 768 checks each |
| v43 soft DF | v118 | 232/232 batches, 3510 calls per ABI/backend |
| v40 object ABI | v118 | 101/101 command checks |
| v103 mixed library ABI | v118 | 32 links, 64 guests, 45 rows each |
| v42 compiled DF arithmetic | v118 and v119 | 24/24 each, 257 exact results per cell |
| v115 composed programs | v118 and v119 | 48 links, 96 guests each |
| v116 price hooks | v118 and v119 | 16 traces, 384 checks each |
| Common archive parity and installation | v119 | PASS |

v77 exact observations: SF 22080, DF 1344, identity 6400, pool 6544.
Raw72 and soft DF include targeted KA10/KI10 execution controls; this
is not a full later-processor regression. All 48 final composed DXRs
and their section sizes, stack sentinel observations and model timing
records are identical to v118 and v114. The measured F8 resident and
speed gains are retained. The complete arithmetic member set is 395
native versus 903 portable TEXT words. The shared signed/unsigned DF
cast member is 40 words. All counts are 36-bit words. Stack sentinel
measurements remain lower bounds and AAP V2 ticks are model estimates.

## DAIMOS acceptance

Final v119 fresh native/portable INIT and KCORE static links 4/4 PASS.
A fresh Type166 SIMH boot executes nine KCC/GCC base/GCC PDP6
caller-library formatter combinations and both optional console
adapter probes, 11/11 PASS. Actual console output and status verified.
Preserve the native71 DAIMOS ABI and existing formatter contracts;
no raw72 OS support or new console functionality is implied. Earlier
unrelated OS changes remain untouched.

## Source-bound reconciliation and remaining boundary

PDP6-GCC-FLOAT-FORMS-20261204-V120.json in pdp10-testkit/manifests
regenerates byte-identically with inventory-gcc-pdp6-floating-v117.py.
Only the source_sha256 field differs from V117, specifically gcc.c.
24 source hashes, 240 candidate mnemonic spellings, 158 generated
assembly files, 38 emitted spellings and 85 actually executed numeric
opcodes, all with historical direct-sample evidence. This does not
establish every address class or assembler rewrite. Preserve V11 and
V117 history. Task G remains open and deployment_ready=false.

Supported domain: canonical D-format arithmetic, defined C casts and
qualified comparisons, native71/raw72 bare GCC, native or portable
static selection. Noncanonical arithmetic support is limited to the
F5-qualified domain; noncanonical comparisons and casts are not
promised. G-format execution, C++ library, later CPU redundant DF sign
semantics and complete cross-processor regression remain separate.
No physical timing claims or physical hardware tests. No production
installation, commit or push.

## Retained evidence

Private stage HOME/tmp/pdp6-task-f9-v118.pEGzwUJV, build-v118,
first prefix-v118, build-v119 and final prefix-v119. Build and all
regression logs are retained in the stage parent. Final cc1 SHA256:
3ea8b7f1dd8ff098403f54a59dfeb10e7b13d677ab991ef81f12d29e60eb6f13.
Final source inventory SHA256:
a33ad59b365c6526bc38dead9b9a47f6af0a2566126b374e7ca9ddbcc83a105a.
Actual final DAIMOS static-link evidence HOME/tmp/
daimos-gcc-static-libgcc-v102.Zx0vzZHb and boot/console evidence
HOME/tmp/daimos-float-libc-v107.mWMwulXl. Initial v118 relocation
failure and missing bootstrap header logs retained, not counted as
passes. Next: Task G current source-based coverage audit.
