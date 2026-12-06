# PDP-6 architecture-specific static runtime multilib (F6.1, v96)

2026-12-04. F6.1 completed; F6.2 link and fixture qualification remains
open. User decision: architecture-specific static linking, not runtime
CPU detection, duplicated resident implementations or dispatch code.
Keep the canonical DF storage and existing integer ABI metadata.

## Selection contract

The bare GCC target has four logical and physical libgcc combinations.
Relative to lib/gcc-lib/pdp10-dec-none/3.2:

| Architecture | Native71 | Raw72 |
| --- | --- | --- |
| Default, base, other CPUs | libgcc.a | raw72/libgcc.a |
| 166 (pdp6 alias) | pdp6/libgcc.a | pdp6/raw72/libgcc.a |

Canonical CPU-name processing precedes multilib selection. An effective
-mcpu architecture default becomes -march only if explicit -march is
absent; tuning remains independent. No extra user-facing switch.
The existing rule that either raw72 flag wins is unchanged. The driver
requires its selected directory to match the effective architecture and
integer ABI; a missing selected archive or unconfigured multilib is fatal.
It can search other normal prefixes for that same combination, but never
fall back across the architecture or integer ABI dimension. An explicit
archive override is still subject to the existing DOBJ integer ABI checks
on linked objects and extracted members. No new floating ABI tag or
claim that differently named same-ABI archives are incompatible.

## Build and installation

Bare t-none defines MULTILIB_OPTIONS march=166 mlong-long-72bit and
MULTILIB_DIRNAMES pdp6 raw72. The native assembly members are excluded
from portable directories using existing LIB1ASMFUNCS_EXCLUDE. New
LIB2ADD_EXCLUDE in Makefile.in/mklibgcc.in likewise excludes the four
portable softdf C members from the two native directories (both compile
rules and archive lists). No effect on targets without exclusions.
Each native archive has one shared ADD/SUB member and three separate
NEG/MUL/DIV members. All members retain their normal symbol names.
Build.sh checks the presence of all four staged archives and installs
native assembly include files along with libgcc1.s.

Normal incremental GCC build regenerated the driver, cc1 and multilib
header. The first query read an older generated specs file, correctly
rejected by strict selection; the standard specs target regenerated it.
Normal make libgcc.a then built all four archives, not manual member
replacement. The ordinary install-libgcc target installed all four into
a private destination; every installed archive byte-identical to its
build output. A complete fresh build and full install remain F9.

Each native71 archive has 57 members and each raw72 archive 55, all
65 public symbols. Arithmetic text 395 words native, 903 portable.
All arithmetic and narrowing member contents equal the F5/F4 qualified
candidates. Portable members all equal v94; native raw72 all equal v92;
other native71 members also equal v92 except checked integer addition
and subtraction (__addvdi3 76 -> 72 words, __subvdi3 82 -> 80). Their
normal architecture-specific code generation differs, not the ABI.
768/768 existing signed-overflow checks pass.

## p10run and libc

Host p10run.c queries the driver with the same machine-derived -march
and --gcc-extra options passed to compilation. Last explicit architecture
overrides the machine default; precompiled assembly controls must also
supply the intended architecture when different. It does not infer a
processor by scanning the linked instruction stream. Raw72 libc remains
in the portable raw72 freestanding directory, located with a separate
base archive query using the same ABI. Native71 libc selection unchanged.
No duplicate libc installation or runtime dispatch. Architecture-specific
library qualification, if required, remains F7.

## Initial qualification

- 162 canonical architecture/alias/default/tuning selection cases,
  exact assembly comparisons; 24 expected invalid-option rejections.
- Standard-built native and portable mixed SF/DF/DI C suites 96/96
  guests each, 61440 intermediate results, both integer ABIs, four
  optimization levels, AAP/SIMH; paired executable images identical.
- New test-gcc-pdp6-static-multilib-v96.py: all four archive indexes,
  member counts, arithmetic size and ABI checks; separate -S/DAS vs -c
  objects byte-identical. Eight driver links byte-identical to explicit
  DLINK, including mixed base/native objects; independent DARC extraction
  and linked image replay. Exactly __main and the chosen __muldf3 member
  extracted; no second arithmetic body. Four additional links using
  previous compiler objects. 24/24 AAP/SIMH guest runs, including C
  compilation through p10run. Eight explicit incompatible-ABI link
  rejections and two missing native archive rejections in relocated
  private tree with portable archives still present.
- Existing relocated-tool test updated to all four combinations, passes;
  v39 multilib selection tests updated, 5/5 compiled ABI probes pass,
  shared raw72/neutral libc checks pass.
- Existing arch, narrowing, native arithmetic, profiling and related
  replay fixtures updated to request matching architectures. New test
  registered in SPECIAL_TESTS.tsv; broader legacy raw72/softdf/cost
  fixture migration remains F6.2, not claimed complete.

## Staging and evidence

HOME/tmp/pdp6-task-f6-v95.DQpHzOZd:
- build-v95.log, specs-v95.log, libgcc-build-v95.log
- prefix-v95 (private four-archive compiler and rebuilt p10run)
- install-libgcc-v96 (private standard install-libgcc result)
- install-libgcc-v96.log, p10run-build-v95.log

Archive SHA256 in directory order . / raw72 / pdp6 / pdp6/raw72:

    36900d9ebc2e64bd5cc70844c9d7bfb3425a4dd043c5ce2b19483f75f8fd6720
    665a4322422bd04efc609013899e15eab2c3a0df2dc60f1d906ae93ea1420070
    26fd3464910ce27e351319ad46e264a25bd8dc81996beb0ebe3b3440b500c8e9
    e6dd20bfb834a252414b3006f6e65a3fdc5895b9604742447e660afe0b5e9f8f

Evidence directories under HOME/tmp:
- gcc-pdp6-arch-v71.x6m8yb8h
- gcc-pdp6-trapv-v20.uv40g77m
- gcc-pdp6-mixed-arithmetic-v93.giu4g5oh (native), .2942o88l (base)
- gcc-pdp6-static-multilib-v96.hwfs5gry
- gcc-relocated-tools-v48.kvf12xy3
- gcc-multilib-v39.qucnmhjk

F6.2 open: migrate remaining legacy archive/replay fixtures and finish
partial-link and old object-format controls. No production installation,
commit or push. F7-F9 and G remain open.

## Final F6 follow-up (v99)

F6.2 and F6 closed for the supported static link contract. See
GCC-PDP6-STATIC-LINK-20261204-V99.MD for migrated fixtures, exact DF
oracle, matrix archive selection and MRES/object-format qualification.
General GNU -r remains unsupported; no new partial-link feature.
