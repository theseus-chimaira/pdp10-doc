# DAIMOS LIBC STRINGS

Historical DAIMOS libc implementation and qualification reports. Original measurements, source identities and experimental scope are retained. The historical DSH candidate sizes and archived source names are not current production claims.

<a id="native-strings"></a>

## DAIMOS native string library (V73)

Completed source integration. User direction: keep applications in C,
use highly optimized native libc routines, and apply historical ideas
to reduce RAM without sacrificing hot-path performance.

### Historical design

TENEX BASIC STCPY. in cusps/brtp.mac:1226-1243 uses whole-word copies
and ILDB/IDPB byte transfer. FLECS CATSTR/CATSUB/CON in
deccusps/10s.mac:279-354 primes the byte pointers once and shares
a short byte-copy loop. These are local historical source checkout
07760e1 under pdp10-assembler-reference-20261206-v1/tenex.
The native C string routines use the same pointer-priming principle
for 9-bit characters, rather than copying the historical string ABI.
Separate entry modules deliberately avoid pulling unrelated routines
into a small process. There is no portable duplicate implementation.

### Implementation and sizing

The eight functions formerly grouped in userland/libc/string.c are
now independent assembler archive members. Public names and native
C ABI are unchanged. Preserve AC1 as the original destination on
copy/concatenation calls. AC2..7 and AC0 are caller-saved.
No stack frame. Only strtok has one BSS word, its continuation pointer.
Character searches use the unsigned 9-bit character value; NUL
terminators, exact bounded copies, strncpy padding and strncat
termination are retained. The new strncat zero-count fast path returns
without touching the already valid destination.

Copy loops use native ILDB/IDPB after adding nine to the pointer's
position field. The initial LDB/DPB/IBP implementation was 108 TEXT;
the selected pointer versions are 107 TEXT and avoid two per-byte IBPs.
The unselected intermediate files remain only in private evidence.

| Archive member | TEXT | BSS |
|---|---:|---:|
| strcpy-v2 | 8 | 0 |
| strncpy-v2 | 13 | 0 |
| strcat-v2 | 11 | 0 |
| strncat-v2 | 15 | 0 |
| strchr-v1 | 9 | 0 |
| strrchr-v1 | 10 | 0 |
| strcspn-v1 | 14 | 0 |
| strtok-v1 | 27 | 1 |
| Total | 107 | 1 |

All DATA0. The original KCC string.dobj has TEXT285/BSS1, GCC
string.dobj has TEXT181/BSS1. Native total saves 178 words (62.46
percent) versus KCC, 74 versus GCC. Real savings are per linked
program, not a global memory reservation. All eight single-symbol
links with the actual libc.a are byte-identical to links against
the corresponding single object. No other string member is extracted.

MAKE previously linked the entire string.dobj. It now links a small
local archive from the same authoritative assembler sources, avoiding
any unneeded string member. Fresh control/candidate native builds
with both compilers:

| Compiler | Control image octal | Candidate image octal | Initial saved words |
|---|---:|---:|---:|
| GCC v260 | 023232 | 022745 | 182 |
| KCC | 025140 | 024503 | 286 |

BSS001610->001607 octal (one word). Both candidate DXR checks pass,
and maps contain none of the eight new string symbols. Actual MAKE
guest workload not rerun in this slice. No DSH size savings claimed.

The libc Makefile now defaults to KCC using CC=kcc (command-line
override remains supported). The former CC?=kcc was defeated by
GNU make's built-in CC=cc. The observed brk-malloc fixture link
failed with host compiler option errors, not a compiler defect.
Fresh implicit and explicit KCC archives are byte-identical:
5e2c88fdce924efe4d0cc5703dcd56bdc45b98b69685df74831032e1522b26d3.
No installed tool or compiler changed.

### Qualification

Native expected-value/guard tests cover all 16 source/destination
9-bit alignments, lengths0..23 and bounds0..24, high 9-bit digits,
search hits/misses/NUL, padding, tokenizer continuation, changing
delimiters, empty strings and repeated delimiters. Full GCC and
KCC SIMH PASS. GCC AAP lengths0..7 PASS. Original KCC AAP lengths0..7
hit the 120-second wall limit; retain the failure evidence. Reduced
KCC AAP lengths0..3, all alignments and standalone tokenizer cases
PASS (13026898 instructions). No semantic mismatch reported.
The final harness explicitly selects the smaller KCC AAP cell.

The eight archive extraction tests PASS. Six existing testkit
scripts formerly referencing string.c or string.dobj were updated
to use actual libc.a for optional string symbols: brk-v1,
oom-brk-exhaust-v984, libc-heap-printf-v1813, d6set1-scratch-v1,
brk-malloc-v1, sprintf-float-v33. All six link stages and resulting
DXR checks pass after the default-CC fix. Their guest portions
were not rerun. The host memcpy sanity target no longer names the
removed string.c (which did not implement memcpy).

### Native instruction counts

Same GCC v260 caller, original KCC-built string assembly versus
selected native member; AAP batch instruction counter. Each
function has 32 varying lengths/alignments, with identical setup
and checks in the two runs. Counts include the complete fixture,
not just the routine. All sixteen executions PASS.

| Routine | Old | Native |
|---|---:|---:|
| strcpy | 20184 | 18376 |
| strncpy | 22407 | 18476 |
| strcat | 34245 | 30453 |
| strncat | 35868 | 30752 |
| strchr | 19053 | 17624 |
| strrchr | 22712 | 19816 |
| strcspn | 25221 | 21222 |
| strtok | 45281 | 31822 |

Reduction 7.5..29.7 percent across these complete workloads.
No exact physical PDP-6 timing or universal short-string speed
claim. Core memcpy, memmove, memset, numeric conversion, stdlib
allocator and formatted output were not changed. The historical
whole-word copy and shared-path ideas remain candidates for them;
do not add parallel primitives without a measured need.

### Evidence

    HOME/tmp/libc-strings-v73.mKxAGf
    HOME/tmp/libc-native-strings-tests-v73.03ut8g
    HOME/tmp/libc-strings-kcc-aap-v73.w06wVo
    HOME/tmp/libc-string-speed-v73.E5Fnrq
    HOME/tmp/libc-string-archive-v73.kR8Cya

Testkit tests/validation/daimos-libc-native-strings.c
and .sh, daimos-libc-string-speed.c and .sh,
daimos-libc-string-archive.sh. The speed harness takes
the retained pre-change KCC string assembly as its control argument.

Production libc source changes, no install or commit. V70 remains
the DSH experimental basis; accepted production shell V54.


## Canonical string regression names (2026-12-14)

All four native string compiler/emulator configurations pass before
rename. The fixture is byte-identical and the renamed runner is syntax
checked; that long matrix was not repeated under the new filename.
The archive runner now uses the current unversioned member names; all
eight exact direct/archive image comparisons pass after rename. The
speed runner uses the original archived KCC control assembly from
libc-strings-v73.mKxAGf/control-kcc/userland/make/libc/string.s
(SHA256 b33cde3fa6661737fb916f24a51ffd16f8dc422708fc86d576cfbf482c043ed5).
All eight AAP pairs pass with the same step counts before/after rename.
Control/native steps: strcpy 14645/12837, strncpy 16770/12839,
strcat 24054/20262, strncat 25579/20463, strchr 13947/12518,
strrchr 16662/13766, strcspn 20347/16348, strtok 39115/25656.
These are replay measurements, not new production optimizations.
