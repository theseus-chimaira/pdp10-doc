# GCC 3.2 PDP-10 CLEANUP TODO

DATE: 2026-06-19

SCOPE: KEEP THE EXISTING 'GCC-3.2-PDP10' TREE CLEAR, TESTABLE, AND MAINTAINABLE.

PRIMARY RULE: PRESERVE VERIFIED COMPILER BEHAVIOR DURING CLEANUP.

SECONDARY RULE: DO NOT TRY TO MOVE LITERALLY EVERY PDP-10-RELATED LINE INTO 'GCC/CONFIG/PDP10'. SOME COMPILER-WIDE ABSTRACTIONS ARE GENUINELY NEEDED FOR PDP-10'S 9-BIT C BYTES, 36-BIT HARDWARE WORDS, BYTE POINTERS, PACKED FIELDS, AND UNUSUAL FLOATING FORMATS. THE GOAL IS TO MOVE PDP-10 POLICY INTO 'GCC/CONFIG/PDP10' AND LEAVE ONLY SMALL, DOCUMENTED, TARGET-GENERIC HOOK SITES IN THE GCC CORE.

## Integrated source consolidation

2026-12-17: master fast-forwarded from `fa78b6c1` to `c118d416`
and published. The nine commits replace the host build and install
scripts with the root GNU Makefile, consolidate optional runtime
archive builders and share target constant decoding, symbolic address
traversal, physical word RTL, floating pair moves and exact-width
integer normalization. Recognizer validation accepts scratch clobbers
without relaxing SET destinations.

The existing local qualification source tree matches all 1904 tracked
files. Final exact-width candidate: 81 target comparison files match
byte for byte; focused SIMH matrix 396/396 PASS. The preceding archive
consolidation has 58 exact archive/assembly files and an isolated
installation PASS. The generated recognizer is unchanged. The final
private cc1 SHA256 is
`a7d98f1233d79fd06234608b84151d92173a357eb799014a0923459c59d9ee76`.
Evidence: `$HOME/tmp/gcc-make-qualification.8JyEi0lm`.

The published source is now the four-host installed cc1 baseline.
The earlier OpenBSD comparison failure was in the private harness:
stdout and stderr were merged, so diagnostics contained different
absolute include-directory paths. Both actual 81-file hash lists
match exactly. Separate diagnostics from the existing hash comparison;
no compiler correction or new verification policy is required.

Final c118d416 host qualification on Alpine, Basilisk, Termux and Kerberos:
all 1904 tracked source files match, private builds/installations
pass, all 81 target files and 58 archive/assembly files match on each.
The same 81-file comparison with each host's retained live runtime
also passes. On Alpine the candidate with the retained runtime passes
32 ABI links / 64 guest runs (45 rows per guest). The private canonical
runtime passes four math extraction checks, both stdio formatter
extraction checks and twelve negative controls. The following cc1
binaries were then atomically published with the existing installer,
retaining the previous driver, runtime and all other tools. Each live
post-install 81-file replay passes. Installed cc1 hashes:

- Alpine: `a7d98f1233d79fd06234608b84151d92173a357eb799014a0923459c59d9ee76`
- Basilisk: `3d9fb7ddb36afecda000cd6e882eed0f299c1f84dc12e370fce3af3096d7c5c4`
- Termux: `b08478d16e27ee9e355f1f45f8302710e6095156f940d3bf47548c8fadc0fec4`
- Kerberos: `89c339484e5c5b236774581682b0607e3d65b7a8a290af6917f02ab39e12f0ac`

Evidence: `$HOME/tmp/gcc-host-replay.dD7BElas`; local ABI guest logs
in `$HOME/tmp/gcc-pdp6-library-abi-v103.ylq3thmu`. Previous cc1 backups
are in the host-specific cc1-publication directories:

- Alpine: `gcc-host-replay.dD7BElas/cc1-publication.FQmNu7bc`.
- Basilisk: `gcc-make-qualification.R8cZ2Yd2/final-replay/cc1-publication.nCkvOjKs`.
- Termux: `$TMPDIR/gcc-make-qualification.0jgwGYjs/final-replay/cc1-publication.7VlKREuO`.
- Kerberos: `gcc-make-qualification.vNudqPCE/final-replay/cc1-publication.cZxXQWJt`.

The existing H1024 historical runner and hash-bound workload inputs
reproduce all 1024 nofold and 1024 legacy profiles: each mode has
516 EXACT and 508 REUSED cases, with zero changes in object hashes,
resident words, ticks or peak stack against the previous integrated
report. This reuses identity-bound timing and execution results, not
2048 new guest runs. G462 reproduces 454 assembly hashes; the other
eight (BLT crossover) differ only in MD source-line comments, also
relative to fa78b6c1. All eight reassembled canonical DAS objects match.
Reports: `gcc-host-replay.dD7BElas/historical-replay`.

The final native OpenBSD build, private installation, 81 target and
58 archive/assembly comparisons, retained-runtime replay and live
post-install replay all pass. The private publication script used a
shell function named hash, which conflicts with OpenBSD sh parsing;
renaming the function before retrying resolved it. No compiler or
production installer change. The existing registered testkit check
now recognizes the GCC root Makefile (d2419471); the GCC-focused
entry-point and privilege checks pass. The full cross-repository
check fails on a pre-existing nonidentical daimos-testkit shared
helper copy; other repository changes are outside this GCC scope.

Retain the live runtime: the private canonical archive
set includes renamed and changed files, including four different
libgcc archives; equality to the private reference is not production
runtime migration acceptance. No KA10 cost model change or new
verification policy. Full production system qualification remains
separate.

## Naming policy for the PDP-10 compiler

Use functional names for development-owned C identifiers, RTL patterns,
UNSPEC names, build scripts and runtime modules. Generated instruction
numbers and numeric ABI values are independent of their symbolic names.
Retain upstream component and architecture names, vector mode names,
and actual format/ABI versions.

The Type 166 cost headers in gcc/config/pdp10 use functional groups:
base, register-arithmetic, memory-float, stack-branch, byte-memory,
scalar-bounds, memory-update, literal-byte-halfword, block-transfer,
rebuilt-byte, zero-both, byte-pointer-bounds, unary-boolean,
shift-bounds, scale-float and compare-skip. The scalar header generators
in pdp10-testkit reproduce these headers. pdp6-cost-model.h contains
the host-only address/carry helpers. The native, portable and nonbare
D-format cost domains remain distinct; the unoptimized measurements
are retained separately as reference data. Inline narrow conversion
prices and SF-to-DF widening prices remain distinct. Earlier defective
narrow-conversion samples are not used by the current cost selector.
These are sampled/nominal Type 166 costs, not universal timing bounds.

See [P10PERF-GCC-PDP6-COST.MD](P10PERF-GCC-PDP6-COST.MD) for the
consolidated technical basis and historical qualification of the cost
model.

pdp10-cpu-names.h supplies the CPU aliases and capabilities.
pdp10-166-df-addneg.s, pdp10-166-df-muldiv.s and pdp10-raw72-*.s
are the Libgcc assembly sources. Keep all four native/portable,
71/72-bit integer multilib variants independently buildable.
The installation directory gcc-lib/pdp10-dec-none/3.2 and the
upstream libstdc++-v3 name identify actual component versions,
not development revision tags.

---

## Consolidated build and backend architecture

The isolated pdp10-gcc consolidation branch retains the historical
configured GCC Makefiles beneath a root GNU Make driver. Build and
staged publication are separate; only publication can request elevated
privileges. The canonical KCC common freestanding implementation
remains the owner of the common runtime. One optional-archive builder
handles native and raw72 profiles without merging independent archives
or changing the ABI. All four libgcc multilibs remain required.

String constant storage flags, element counts and decoding are shared
through tree.h and tree.c. Floating constant word extraction is shared
between literal output and split pair moves. Signed 36-bit integer
interpretation is shared by the ADJBP and global pointer folding paths.

Symbolic RTL decomposition uses one traversal with two explicit offset
domains. The host domain accepts CONST_INT addends without truncation
to a target word; the physical domain accepts the existing word36
decoder and reduces the accumulated offset modulo 2**36. A successful
expression has at most one SYMBOL_REF or LABEL_REF. Results are
published only after successful traversal. The right branch of PLUS
is visited iteratively, so no additional recursive frame is needed
for it. Do not substitute physical-word offsets for host displacements.

Qualification of the completed structural changes on Charybdis
includes 81 identical target object, image and map files, 124 string
matrix cells, 496 floating/pair/ADJBP matrix cells, 400 symbolic
address matrix cells, and the separate extended-address object/link
oracles. The optional KLH10 guest checks were skipped because the
executable was absent. The native/raw72 archive builder preserves
24 direct output files and 58 installed archive/assembly files.
The original Makefile qualification passed on four hosts; subsequent
consolidation excludes Kerberos and requires native qualification on
Charybdis, Basilisk and Android before production integration.
These results do not constitute a full compiler release qualification.

### Direct port to modern GCC

GCC 4.7 is no longer an intermediate porting target. The selected
upstream baseline is GCC 16.2, commit
78d4ac73dd391005b895a6148cd9831e28e1208b
(tag releases/gcc-16.2.0 in the local upstream mirror).

Keep master as the production GCC 3.2 compiler and consolidation as
a tested architectural reference. The experimental modern-port branch
is to originate from the upstream GCC release, not from a merge of
the GCC 3.2 tree. Further legacy consolidation is driven by concrete
porting needs; completion of this historical cleanup TODO is not a
prerequisite. See [GCC-MODERN-PORT.MD](GCC-MODERN-PORT.MD) for the
port architecture and shared testsuite strategy.

The physical-word RTL interface in pdp10-protos.h supplies
pdp10_gen_word36_constant, pdp10_plus_constant_word36 and
pdp10_decompose_symbolic_word36. The word container is shared; the
actual RTL representation remains backend-owned. Exact-width integer
recognition and normalization likewise live behind backend interfaces.
These are reusable semantic references, not promises that GCC 16
can use GCC 3.2 RTL signatures unchanged.

The DI/DF move consolidation retains distinct machine constraints
and instruction lengths while sharing DF output templates between
CPU classes. genrecog accepts SCRATCH in CLOBBER without treating it
as a valid ordinary SET destination. Generated recognizer source
is byte-identical across this diagnostic correction.

The efd444a0 state passed native build, isolated installation and
81 exact target file comparisons on Charybdis, Basilisk and Android;
all 58 installed archive/assembly hashes agreed. The move matrix
passed 684 cells on Charybdis. The physical-word interface change
361ea9c8 passed 81 target comparisons, 400 address matrix cells and
four extended symbolic object/link tests on Charybdis, and native
build/install plus 81 target comparisons and 58 archive hashes on
Basilisk. Android was unreachable on both retry attempts.
The subsequent exact-width normalization change c118d416 passed
81 target comparisons and 396 matrix cells on Charybdis. Optional
KLH10 guest execution remains unqualified. Kerberos is excluded.
No consolidation build has replaced the production compiler.

## Pointer and qualification references

Phase H historical engineering records:

- [Phase H baselines and qualification](GCC-PDP6-PHASE-H-QUALIFICATION.MD)
- [Phase H physical and packed memory accesses](GCC-PDP6-PHASE-H-PHYSICAL-ACCESS.MD)
- [Phase H addressing and selector optimization](GCC-PDP6-PHASE-H-ADDRESSING.MD)
- [Phase H arithmetic optimization](GCC-PDP6-PHASE-H-ARITHMETIC.MD)
- [Phase H control flow and allocation](GCC-PDP6-PHASE-H-CONTROL-AND-ALLOCATION.MD)
- [Phase H GCC and KCC comparison](GCC-PDP6-PHASE-H-KCC-COMPARISON.MD)


- [GCC PDP-10 pointer representation and correctness](GCC-POINTER-SEMANTICS.MD)
- [GCC PDP-6 pointer optimization](GCC-PDP6-POINTER-OPTIMIZATION.MD)
- [GCC PDP-6 compiler evidence requalification](GCC-PDP6-EVIDENCE-REBIND.MD)
- [GCC PDP-6 runtime and observer qualification](GCC-PDP6-RUNTIME-AND-OBSERVER-QUALIFICATION.MD)
- [GCC PDP-6 optimization phase requalification](GCC-PDP6-PHASE-REQUALIFICATION.MD)

## 0. CURRENT INSPECTION SUMMARY

THE PDP-10 BACKEND IN GCC 3.2 IS NOT ISOLATED. IT INCLUDES A LARGE NORMAL BACKEND PLUS MANY GENERIC GCC CHANGES.

IMPORTANT PDP-10 BACKEND FILES:

'''TEXT
GCC/CONFIG/PDP10/PDP10.C          MAIN BACKEND IMPLEMENTATION
GCC/CONFIG/PDP10/PDP10.H          TARGET MACROS, ABI, LAYOUT, OPTIONS
GCC/CONFIG/PDP10/PDP10.MD         MACHINE DESCRIPTION
GCC/CONFIG/PDP10/PDP10-PROTOS.H   BACKEND PROTOTYPES
GCC/CONFIG/PDP10/LIBGCC1.S        RUNTIME HELPER ASSEMBLY
GCC/CONFIG/PDP10/GAS.H            GAS ASSEMBLER FRAGMENT
GCC/CONFIG/PDP10/MACRO.H          MACRO ASSEMBLER FRAGMENT
GCC/CONFIG/PDP10/MIDAS.H          MIDAS ASSEMBLER FRAGMENT
GCC/CONFIG/PDP10/T-NONE           BARE TARGET FRAGMENT
GCC/CONFIG/PDP10/T-TOPS20         TOPS-20 TARGET FRAGMENT
GCC/CONFIG/PDP10/TOPS20.H         TOPS-20 TARGET HEADER
GCC/CONFIG/PDP10/NETBSD.H         NETBSD TARGET HEADER
GCC/CONFIG/PDP10/XM-*.H           HOST/BUILD FRAGMENTS
GCC/CONFIG/PDP10/README           BACKEND NOTES
'''

HIGH-PRIORITY GENERIC GCC FILES CONTAINING PDP-10 HOOKS OR PDP-10-ADJACENT BEHAVIOR:

'''TEXT
GCC/EXPR.C
GCC/EXPMED.C
GCC/VARASM.C
GCC/FUNCTION.C
GCC/C-TYPECK.C
GCC/C-COMMON.C
GCC/BUILTINS.C
GCC/CALLS.C
GCC/EMIT-RTL.C
GCC/FINAL.C
GCC/COMBINE.C
GCC/CSE.C
GCC/REAL.C
GCC/REAL.H
GCC/LIBGCC2.C
GCC/LIBGCC2.H
GCC/DEFAULTS.H
GCC/DOC/TM.TEXI
'''

CRUDE MARKER COUNT FROM INSPECTION, USEFUL ONLY AS A TRIAGE GUIDE:

'''TEXT
64  GCC/EXPR.C
45  GCC/REAL.C
21  GCC/VARASM.C
18  GCC/EXPMED.C
18  GCC/DOC/TM.TEXI
15  GCC/C-TYPECK.C
15  GCC/C-COMMON.C
10  GCC/BUILTINS.C
8   GCC/FUNCTION.C
5   GCC/DWARF2ASM.C
5   GCC/COMBINE.C
4   GCC/DEFAULTS.H
4   GCC/CALLS.C
4   GCC/EMIT-RTL.C
3   GCC/REAL.H
3   GCC/C-COMMON.H
2   GCC/TOPLEV.C
2   GCC/OPTABS.C
2   GCC/CSE.C
1   GCC/LIBGCC2.C
1   GCC/RTL.C
1   GCC/SIMPLIFY-RTX.C
'''

KNOWN PDP-10-SPECIFIC ABSTRACTIONS/MACROS SEEN DURING INSPECTION:

'''TEXT
REAL_BITS_PER_UNIT
REAL_UNITS_PER_WORD
EXTRACT_FIELD_AS_BITFIELD_P
BITS_PER_BITFIELD_UNIT
DATA_PADDING
LOCAL_SIZE
STACK_SLOT_SUBWORD_BITPOS
MD_ARRAY_OFFSET
MD_EXPAND_BINOP
MD_CONVERT_POINTER
MD_SIMPLIFY_UNSPEC
MD_EXPAND_ADDR_EXP
MD_COMPARE_AND_JUMP
TARGET_FLOAT_FORMAT
'''

CORE TARGET MODEL TO PRESERVE:

'''TEXT
C BYTE/UNIT SIZE:       9 BITS
HARDWARE WORD SIZE:    36 BITS
C UNITS PER WORD:      4
REAL MEMORY WORD UNIT: 36 BITS
PDP-6/KA10 BASELINE:   REQUIRED
NATIVE SELF-BUILD:     SHOULD REMAIN PRACTICAL ON 256KW CLASS MACHINES
'''

---

## 1. DESIRED FINAL SHAPE OF THE CLEANED GCC 3.2 TREE

THE CLEANED TREE SHOULD HAVE THIS STRUCTURE CONCEPTUALLY:

'''TEXT
GCC/CONFIG/PDP10/
    PDP10.C             ALL PDP-10 POLICY AND SPECIAL EXPANSION LOGIC
    PDP10.H             MACRO DEFINITIONS, HOOK BINDINGS, LAYOUT CONSTANTS
    PDP10.MD            RTL PATTERNS
    PDP10-PROTOS.H      PROTOTYPES
    LIBGCC1.S           PDP-10 HELPER ROUTINES
    GAS.H               ASSEMBLER FLAVOR FRAGMENT
    MACRO.H             ASSEMBLER FLAVOR FRAGMENT
    MIDAS.H             ASSEMBLER FLAVOR FRAGMENT
    T-*                 TARGET MAKE FRAGMENTS

GCC GENERIC FILES:
    EXPR.C              TINY GENERIC HOOK CALL SITES ONLY
    EXPMED.C            TINY GENERIC HOOK CALL SITES ONLY
    VARASM.C            TINY GENERIC HOOK CALL SITES ONLY
    FUNCTION.C          TINY GENERIC HOOK CALL SITES ONLY
    C-TYPECK.C          TINY GENERIC HOOK CALL SITES ONLY
    C-COMMON.C          TINY GENERIC HOOK CALL SITES ONLY
    BUILTINS.C          TINY GENERIC HOOK CALL SITES ONLY
    REAL.C/REAL.H       MINIMAL FLOAT-FORMAT REGISTRATION ONLY
    DEFAULTS.H          DEFAULT DEFINITIONS FOR PDP-10-NEEDED ABSTRACTIONS
    DOC/TM.TEXI         DOCUMENTATION FOR INTENTIONAL GENERIC ABSTRACTIONS
'''

ACCEPTABLE GENERIC CODE:

'''C
#IFNDEF REAL_BITS_PER_UNIT
#DEFINE REAL_BITS_PER_UNIT BITS_PER_UNIT
#ENDIF
'''

'''C
#IFDEF MD_EXPAND_ADDR_EXP
  RTX TMP = MD_EXPAND_ADDR_EXP (...);
  IF (TMP)
    RETURN TMP;
#ENDIF
'''

BAD FINAL SHAPE:

'''C
#IFDEF PDP10
  /* 80 LINES OF PDP-10 BYTE-POINTER POLICY DIRECTLY INSIDE EXPR.C. */
#ENDIF
'''

THE CLEANED GCC 3.2 TREE SHOULD BE USABLE AS A DOCUMENTED LOCAL FORK, NOT NECESSARILY AS AN UPSTREAMABLE PATCH.

---

## 2. PHASE A: FREEZE BASELINE AND MAKE VALIDATION REPRODUCIBLE

GOAL: CREATE AN EXACT BEHAVIORAL BASELINE BEFORE REFACTORING.

### A1. PRESERVE BASELINE SOURCE

- [ ] CREATE READ-ONLY OR ARCHIVED BASELINE FROM UPLOADED 'GCC-3.2-PDP10.TAR.GZ'.
- [ ] RECORD SOURCE HASH OF THE ARCHIVE.
- [ ] RECORD EXTRACTION PATH.
- [ ] RECORD HOST COMPILER, HOST OS, AND BUILD COMMAND.
- [ ] CONFIRM WHETHER 'BUILD.SH' IS THE CANONICAL BUILD ENTRY POINT.
- [ ] RECORD WHETHER THE BUILD CURRENTLY SUCCEEDS WITH HOST 'GCC'.
- [ ] RECORD WHETHER THE RESULTING PDP-10 GCC CAN COMPILE AT LEAST ONE TRIVIAL C FILE.

SUGGESTED ARTIFACT:

'''TEXT
TOOLCHAIN/GCC/CLEANUP/BASELINE.MD
'''

### A2. CAPTURE BASELINE BACKEND INVENTORY

- [ ] COUNT LINES IN 'GCC/CONFIG/PDP10/*'.
- [ ] COUNT 'DEFINE_INSN', 'DEFINE_EXPAND', 'DEFINE_PEEPHOLE', 'DEFINE_ATTR' IN 'PDP10.MD'.
- [ ] LIST ALL TARGET TRIPLETS CURRENTLY HANDLED IN 'GCC/CONFIG.GCC'.
- [ ] LIST ALL ASSEMBLER FLAVOR FRAGMENTS.
- [ ] LIST ALL '#DEFINE' FEATURE SWITCHES IN 'PDP10.H'.
- [ ] LIST ALL EXTERNALLY VISIBLE BACKEND FUNCTIONS IN 'PDP10-PROTOS.H'.

SUGGESTED ARTIFACT:

'''TEXT
TOOLCHAIN/GCC/CLEANUP/BACKEND-INVENTORY.MD
'''

### A3. CAPTURE GENERIC EDIT INVENTORY

FOR EVERY GENERIC GCC FILE TOUCHED BY PDP-10 LOGIC, RECORD:

'''TEXT
FILE
FUNCTION OR SECTION
MARKER OR MACRO NAME
PURPOSE
CAN MOVE INTO PDP10.C? YES/NO
NEEDS GENERIC HOOK SITE? YES/NO
NEEDS COMPILER-WIDE ABSTRACTION? YES/NO
COVERED BY TEST? YES/NO
STATUS
'''

SUGGESTED ARTIFACT:

'''TEXT
TOOLCHAIN/GCC/CLEANUP/GENERIC-EDIT-INVENTORY.TSV
'''

INITIAL FILES TO CLASSIFY:

'''TEXT
GCC/EXPR.C
GCC/EXPMED.C
GCC/VARASM.C
GCC/FUNCTION.C
GCC/C-TYPECK.C
GCC/C-COMMON.C
GCC/BUILTINS.C
GCC/CALLS.C
GCC/EMIT-RTL.C
GCC/FINAL.C
GCC/COMBINE.C
GCC/CSE.C
GCC/REAL.C
GCC/REAL.H
GCC/LIBGCC2.C
GCC/LIBGCC2.H
GCC/DEFAULTS.H
GCC/DOC/TM.TEXI
'''

### A4. ESTABLISH FOCUSED SMOKE TESTS

DO NOT BEGIN SOURCE CLEANUP UNTIL THESE RUN IN SMALL CHUNKS:

- [ ] TRIVIAL INTEGER ADD/RETURN
- [ ] GLOBAL INT LOAD/STORE
- [ ] LOCAL INT LOAD/STORE
- [ ] CHAR GLOBAL LOAD/STORE
- [ ] CHAR LOCAL LOAD/STORE
- [ ] CHAR ARRAY INDEXING
- [ ] SHORT GLOBAL LOAD/STORE
- [ ] SHORT LOCAL LOAD/STORE
- [ ] STRUCT WITH CHAR FIELDS
- [ ] STRUCT WITH SHORT FIELDS
- [ ] PACKED STRUCT FIELD ACCESS
- [ ] POINTER ARITHMETIC ON CHAR POINTER
- [ ] POINTER ARITHMETIC ON INT POINTER
- [ ] STRING LITERAL INITIALIZATION
- [ ] MEMCPY-LIKE STRUCT COPY
- [ ] FUNCTION CALL WITH CHAR ARGUMENT
- [ ] FUNCTION CALL WITH SHORT ARGUMENT
- [ ] FUNCTION RETURN CHAR
- [ ] FUNCTION RETURN SHORT
- [ ] SIMPLE SWITCH

USE THE EXISTING 'PDP10-C-TESTKIT' WHERE POSSIBLE. IF A TEST DOES NOT EXIST, ADD A SMALL C89 TEST.

### A5. CREATE A CHECKPOINT RUNNER

- [ ] ADD OR ADAPT A RUNNER THAT ACCEPTS EXPLICIT ROW LIST.
- [ ] ADD CHUNKING BY COMPILER PROFILE AND MACHINE.
- [ ] ENSURE EACH ROW WRITES A RESULT FILE ATOMICALLY.
- [ ] ENSURE INTERRUPTED RUNS CAN RESUME WITHOUT DELETING COMPLETED ROWS.
- [ ] ENSURE FOCUSED RUNS CAN EXECUTE ONLY CHANGED-RISK ROWS AFTER EACH PATCH.

REQUIRED TARGET MACHINES FOR CLEANUP CHECKS:

'''TEXT
PDP6
KA10
'''

OPTIONAL LATER:

'''TEXT
KI10
PDP10 FAMILY/BASE PROFILES
'''

---

## 3. PHASE B: CLASSIFY AND DOCUMENT GENERIC ABSTRACTIONS

GOAL: DECIDE WHAT MAY REMAIN IN THE GCC CORE AND WHAT MUST MOVE TO 'GCC/CONFIG/PDP10'.

### B1. DEFINE CATEGORIES

EACH GENERIC EDIT MUST BE ASSIGNED ONE CATEGORY:

'''TEXT
BACKEND-POLICY
    PDP-10-SPECIFIC LOGIC THAT SHOULD MOVE TO PDP10.C.

GENERIC-HOOK-SITE
    SMALL TARGET-CALL SITE IN GENERIC GCC. LOGIC LIVES IN TARGET BACKEND.

COMPILER-ABSTRACTION
    GENUINE COMPILER-WIDE ABSTRACTION WITH NORMAL DEFAULT VALUE.
    EXAMPLE: REAL_BITS_PER_UNIT.

FLOAT-FORMAT
    FLOATING-FORMAT SUPPORT.

RUNTIME-LIBGCC
    RUNTIME HELPER BEHAVIOR OR LIBGCC SUPPORT.

DEBUG-OUTPUT
    DBX/DWARF/TOPS20 DEBUG-FORMAT SUPPORT.

BUILD-SYSTEM
    CONFIGURE, CONFIG.GCC, MAKE FRAGMENT, HOST/TARGET TRIPLET HANDLING.

DEAD-OR-SUSPECT
    OLD CODE THAT MAY NO LONGER BE NEEDED. REMOVE ONLY AFTER FOCUSED TESTS.
'''

### B2. DOCUMENT COMPILER-WIDE ABSTRACTIONS

FOR EACH ABSTRACTION, WRITE:

'''TEXT
NAME
NORMAL DEFAULT
PDP-10 VALUE
WHY GENERIC GCC NEEDS IT
WHICH FILES USE IT
WHICH TESTS COVER IT
WHETHER THE CURRENT BACKEND STILL NEEDS IT
'''

INITIAL ABSTRACTION LIST:

'''TEXT
REAL_BITS_PER_UNIT
REAL_UNITS_PER_WORD
BITS_PER_BITFIELD_UNIT
EXTRACT_FIELD_AS_BITFIELD_P
DATA_PADDING
LOCAL_SIZE
STACK_SLOT_SUBWORD_BITPOS
'''

IMPORTANT NOTE: 'REAL_BITS_PER_UNIT' AND 'REAL_UNITS_PER_WORD' SHOULD NOT BE TREATED AS COSMETIC. THEY EXPRESS THE SPLIT BETWEEN 9-BIT C UNITS AND 36-BIT MEMORY WORDS.

### B3. DOCUMENT TARGET HOOK SITES

FOR EVERY 'MD_*' HOOK, WRITE A CONTRACT:

'''TEXT
HOOK NAME
CALLED FROM WHICH GENERIC FUNCTION
INPUT INVARIANTS
OUTPUT MEANING
RETURNS NULL/ZERO WHEN TARGET DOES NOT HANDLE IT?
SIDE EFFECTS ALLOWED?
PDP-10 IMPLEMENTATION FUNCTION
MINIMAL TEST
'''

INITIAL HOOK LIST:

'''TEXT
MD_ARRAY_OFFSET
MD_EXPAND_BINOP
MD_CONVERT_POINTER
MD_SIMPLIFY_UNSPEC
MD_EXPAND_ADDR_EXP
MD_COMPARE_AND_JUMP
'''

### B4. ADD DOCUMENTATION LOCATION

- [ ] CREATE 'GCC/CONFIG/PDP10/PORTING-NOTES.MD' OR 'README.PDP10-CLEANUP'.
- [ ] KEEP SHORT GENERIC-ABSTRACTION COMMENTS NEAR DEFINITIONS IN 'DEFAULTS.H' OR RELEVANT GENERIC FILE.
- [ ] AVOID LARGE PROSE BLOCKS IN GENERIC GCC C FILES.

---

## 4. PHASE C: MOVE BACKEND-POLICY CODE INTO 'PDP10.C'

GOAL: REMOVE LARGE PDP-10 BLOCKS FROM GENERIC FILES WITHOUT CHANGING BEHAVIOR.

FOR EACH TASK BELOW:

1. IDENTIFY THE EXISTING GENERIC CODE BLOCK,
2. EXTRACT LOGIC INTO A 'PDP10_*' FUNCTION,
3. ADD PROTOTYPE TO 'PDP10-PROTOS.H',
4. BIND IT THROUGH A SMALL MACRO IN 'PDP10.H',
5. LEAVE ONLY A SMALL GENERIC HOOK SITE,
6. RUN FOCUSED TESTS BEFORE CONTINUING.

### C1. 'EXPR.C' CLEANUP

LIKELY RESPONSIBILITY:

- ADDRESS EXPANSION
- ARRAY OFFSET SPECIAL HANDLING
- POINTER CONVERSION HANDLING
- COMPONENT REFERENCE HANDLING
- MEMORY REFERENCE CONSTRUCTION
- BYTE-POINTER ARITHMETIC SUPPORT
- SUBWORD LOAD/STORE EXPANSION

TASKS:

- [ ] IDENTIFY EVERY PDP-10-RELATED BLOCK IN 'EXPR.C'.
- [ ] SPLIT BLOCKS BY PURPOSE.
- [ ] MOVE ADDRESS EXPRESSION POLICY INTO 'PDP10_EXPAND_ADDR_EXP' OR EQUIVALENT.
- [ ] MOVE ARRAY OFFSET POLICY INTO 'PDP10_ARRAY_OFFSET' OR EQUIVALENT.
- [ ] MOVE POINTER CONVERSION POLICY INTO 'PDP10_CONVERT_POINTER' OR EQUIVALENT.
- [ ] MOVE TARGET-SPECIFIC BINARY OPERATION POLICY INTO 'PDP10_EXPAND_BINOP' OR EQUIVALENT.
- [ ] KEEP ONLY HOOK CALLS IN 'EXPR.C'.
- [ ] ADD COMMENTS EXPLAINING WHY GENERIC EXPANSION ASKS THE TARGET FIRST/LAST.

FOCUSED TESTS:

- [ ] CHAR POINTER INCREMENT
- [ ] CHAR POINTER PLUS CONSTANT
- [ ] CHAR POINTER PLUS VARIABLE
- [ ] INT POINTER PLUS CONSTANT
- [ ] STRUCT MEMBER ADDRESS
- [ ] ARRAY MEMBER ADDRESS
- [ ] PACKED FIELD ADDRESS IF ALLOWED
- [ ] LOCAL CHAR LOAD/STORE
- [ ] GLOBAL CHAR LOAD/STORE
- [ ] NESTED CHAR ARRAY INDEXING

### C2. 'EXPMED.C' CLEANUP

LIKELY RESPONSIBILITY:

- BITFIELD EXTRACTION
- BITFIELD INSERTION
- SUBWORD EXTRACTION
- PACKED FIELDS
- BYTE-IN-WORD POSITIONING

TASKS:

- [ ] IDENTIFY PDP-10 SPECIAL CASES FOR EXTRACTION/INSERTION.
- [ ] DECIDE WHICH ARE GENERIC ABSTRACTIONS AND WHICH ARE BACKEND POLICY.
- [ ] KEEP 'BITS_PER_BITFIELD_UNIT' DEFAULTED GENERICALLY IF STILL NEEDED.
- [ ] KEEP 'EXTRACT_FIELD_AS_BITFIELD_P' DEFAULTED GENERICALLY IF STILL NEEDED.
- [ ] MOVE PDP-10 POLICY INTO TARGET FUNCTIONS WHERE POSSIBLE.
- [ ] DOCUMENT BIT NUMBERING EXPECTATIONS FOR PDP-10.

FOCUSED TESTS:

- [ ] UNSIGNED BITFIELD LOAD
- [ ] SIGNED BITFIELD LOAD
- [ ] BITFIELD STORE
- [ ] CHAR FIELD IN STRUCT
- [ ] SHORT FIELD IN STRUCT
- [ ] PACKED CHAR FIELD
- [ ] PACKED SHORT FIELD
- [ ] ADJACENT PACKED FIELDS
- [ ] VOLATILE PACKED FIELD IF SUPPORTED

### C3. 'VARASM.C' CLEANUP

LIKELY RESPONSIBILITY:

- GLOBAL INITIALIZER EMISSION
- STRING LITERAL PACKING
- CONSTRUCTOR EMISSION
- CONSTANTS IN 36-BIT WORDS
- SECTION/DATA PADDING

TASKS:

- [ ] IDENTIFY ALL PDP-10-SPECIFIC DATA EMISSION LOGIC.
- [ ] MOVE TARGET-SPECIFIC PACKING POLICY INTO 'PDP10_ASM_*' OR 'PDP10_DATA_*' HELPERS.
- [ ] KEEP 'DATA_PADDING' AS SMALL DOCUMENTED HOOK IF NEEDED.
- [ ] ENSURE STRING LITERAL EMISSION REMAINS BYTE-CORRECT.
- [ ] ENSURE INITIALIZED CHAR ARRAYS AND PACKED STRUCTS REMAIN BYTE-CORRECT.
- [ ] CHECK ASSEMBLER FLAVOR DIFFERENCES: GAS, MACRO, MIDAS.

FOCUSED TESTS:

- [ ] GLOBAL 'CHAR S[] = "ABC"'
- [ ] GLOBAL 'CHAR S[5] = "ABC"'
- [ ] GLOBAL CHAR ARRAY WITH NON-PRINTABLE VALUES
- [ ] GLOBAL SHORT ARRAY
- [ ] INITIALIZED STRUCT WITH CHAR FIELDS
- [ ] INITIALIZED PACKED STRUCT
- [ ] MIXED INT/CHAR GLOBAL INITIALIZER
- [ ] CONST STRING POINTER

### C4. 'FUNCTION.C' CLEANUP

LIKELY RESPONSIBILITY:

- STACK SLOT SIZES
- SUBWORD LOCAL LAYOUT
- LOCAL VARIABLE PADDING
- FRAME LAYOUT
- TEMPORARY ALLOCATION

TASKS:

- [ ] IDENTIFY USE OF 'LOCAL_SIZE' AND 'STACK_SLOT_SUBWORD_BITPOS'.
- [ ] ENSURE DEFAULTS ARE GENERIC AND HARMLESS.
- [ ] MOVE PDP-10 STACK SLOT CALCULATIONS INTO BACKEND FUNCTIONS WHERE PRACTICAL.
- [ ] DOCUMENT PDP-10 LOCAL LAYOUT FOR CHAR/SHORT OBJECTS.
- [ ] VERIFY NO PERSISTENT GAPS ARE INTRODUCED FOR NON-PAGED PDP-6/KA10 MACHINES.

FOCUSED TESTS:

- [ ] LOCAL CHAR VARIABLES ADJACENT
- [ ] LOCAL SHORT VARIABLES ADJACENT
- [ ] LOCAL CHAR ARRAY
- [ ] LOCAL STRUCT WITH CHAR FIELDS
- [ ] LOCAL PACKED STRUCT
- [ ] FUNCTION CALL PRESERVES LOCAL SUBWORD VALUES
- [ ] RECURSION WITH SUBWORD LOCALS

### C5. 'C-TYPECK.C' AND 'C-COMMON.C' CLEANUP

LIKELY RESPONSIBILITY:

- TYPE CONVERSIONS
- POINTER CONVERSIONS
- CHAR/SHORT PROMOTIONS
- WARNINGS OR SEMANTIC CHECKS AFFECTED BY PDP-10 BYTE POINTERS

TASKS:

- [ ] IDENTIFY ALL PDP-10-RELATED TYPE CHECKING CHANGES.
- [ ] SEPARATE TRUE C SEMANTICS FROM CODE-GENERATION WORKAROUND.
- [ ] MOVE CODEGEN POLICY OUT OF C FRONTEND WHERE POSSIBLE.
- [ ] KEEP ONLY REQUIRED TARGET SEMANTIC HOOKS.
- [ ] ENSURE HOST-INDEPENDENT C89 BEHAVIOR REMAINS UNCHANGED FOR NORMAL TARGETS.

FOCUSED TESTS:

- [ ] CHAR POINTER CONVERSION
- [ ] VOID POINTER CONVERSION
- [ ] STRUCT POINTER CONVERSION
- [ ] INTEGER-TO-POINTER CAST
- [ ] POINTER-TO-INTEGER CAST
- [ ] COMPARISON OF DIFFERENT POINTER TYPES
- [ ] FUNCTION PROTOTYPE WITH CHAR/SHORT ARGS

### C6. 'BUILTINS.C' CLEANUP

LIKELY RESPONSIBILITY:

- MEMCPY/MEMSET/MEMCMP/STRING OPERATION LOWERING
- BUILTIN EXPANSION INVOLVING BYTE UNITS

TASKS:

- [ ] IDENTIFY PDP-10-SPECIFIC BUILTIN HANDLING.
- [ ] MOVE TARGET-SPECIFIC BUILTIN EXPANSION INTO 'PDP10_EXPAND_BUILTIN' HELPERS WHERE POSSIBLE.
- [ ] ENSURE NORMAL TARGETS REMAIN UNAFFECTED.
- [ ] DECIDE WHICH BUILTINS SHOULD BE DISABLED OR LEFT AS LIBC CALLS FOR DAIMON BARE TARGET.

FOCUSED TESTS:

- [ ] STRUCT ASSIGNMENT LOWERED CORRECTLY
- [ ] SMALL MEMCPY EQUIVALENT
- [ ] CHAR ARRAY COPY
- [ ] ZERO INITIALIZATION
- [ ] MEMSET-LIKE CLEARING OF CHAR ARRAY
- [ ] COMPARE GENERATED ASSEMBLY FOR HELPER CALLS VERSUS INLINE EXPANSION

### C7. 'CALLS.C' CLEANUP

LIKELY RESPONSIBILITY:

- FUNCTION CALL ABI CORNER CASES
- ARGUMENT PASSING OF SUBWORD OBJECTS
- RETURN VALUE HANDLING

TASKS:

- [ ] IDENTIFY PDP-10 CALL ABI EDITS.
- [ ] MOVE TARGET-SPECIFIC DECISIONS INTO BACKEND ABI HELPERS.
- [ ] KEEP ONLY TINY CALL SITES IF GENERIC SUPPORT IS UNAVOIDABLE.
- [ ] DOCUMENT CHAR/SHORT ARGUMENT EXTENSION AND PLACEMENT.
- [ ] DOCUMENT STRUCT RETURN BEHAVIOR.

FOCUSED TESTS:

- [ ] CALL WITH CHAR ARG
- [ ] CALL WITH SHORT ARG
- [ ] CALL WITH MIXED INT/CHAR/SHORT ARGS
- [ ] CALL WITH POINTER ARGS
- [ ] CALL WITH STRUCT ARG IF SUPPORTED
- [ ] RETURN CHAR
- [ ] RETURN SHORT
- [ ] RETURN SMALL STRUCT
- [ ] NESTED CALLS WITH SUBWORD ARGS

### C8. 'EMIT-RTL.C', 'COMBINE.C', 'CSE.C', 'SIMPLIFY-RTX.C', 'OPTABS.C' CLEANUP

LIKELY RESPONSIBILITY:

- SPECIAL RTL SIMPLIFICATION
- TARGET-SPECIFIC UNSPEC SIMPLIFICATION
- COMBINE/CSE SAFETY WITH PDP-10 BYTE POINTERS
- SPECIAL OPTAB BEHAVIOR

TASKS:

- [ ] IDENTIFY ALL PDP-10-RELATED OPTIMIZER/RTL CHANGES.
- [ ] CLASSIFY EACH AS REQUIRED OR SUSPECT.
- [ ] MOVE SIMPLIFICATION POLICY INTO 'MD_SIMPLIFY_UNSPEC' OR SIMILAR WHERE POSSIBLE.
- [ ] ADD COMMENTS FOR ANY OPTIMIZER BARRIER NEEDED FOR BYTE POINTERS.
- [ ] AVOID OPTIMIZER HACKS WITHOUT TESTS.

FOCUSED TESTS:

- [ ] RUN AFFECTED ROWS AT '-O0'
- [ ] RUN AFFECTED ROWS AT '-O1'
- [ ] RUN AFFECTED ROWS AT '-O2'
- [ ] RUN AFFECTED ROWS AT '-OS'
- [ ] INCLUDE BYTE POINTER POSTINCREMENT ROWS
- [ ] INCLUDE PACKED FIELD SIDE-EFFECT ROWS

### C9. 'FINAL.C', DEBUG OUTPUT, AND ASSEMBLY OUTPUT CLEANUP

LIKELY RESPONSIBILITY:

- FINAL INSTRUCTION OUTPUT
- DEBUG LABELS
- ASSEMBLER COMPATIBILITY
- TOPS-20 DEBUG OUTPUT

TASKS:

- [ ] IDENTIFY PDP-10 FINAL-OUTPUT CHANGES.
- [ ] MOVE BACKEND-SPECIFIC OUTPUT DECISIONS INTO 'PDP10.C' WHERE POSSIBLE.
- [ ] SEPARATE DAIMON/BARE TARGET FROM TOPS-20/ITS/NETBSD LEGACY OUTPUT.
- [ ] DECIDE WHETHER TOPS-20 DEBUG SUPPORT REMAINS IN CLEANUP SCOPE.
- [ ] DO NOT LET DEBUG-OUTPUT CLEANUP BLOCK CORE C COMPILER CLEANUP.

FOCUSED TESTS:

- [ ] COMPILE SIMPLE FILE TO ASSEMBLY WITH DEBUG DISABLED
- [ ] COMPILE SIMPLE FILE TO ASSEMBLY WITH '-G' IF SUPPORTED
- [ ] VERIFY ASSEMBLER ACCEPTS OUTPUT
- [ ] VERIFY LABELS AND GLOBAL SYMBOLS ARE STABLE

---

## 5. PHASE D: RATIONALIZE FLOATING POINT SUPPORT

GOAL: ISOLATE PDP-10 FLOATING-POINT LOGIC FOR CORRECTNESS AND MAINTENANCE.

### D1. INVENTORY CURRENT FP BEHAVIOR

- [ ] LOCATE ALL 'TARGET_FLOAT_FORMAT' USES.
- [ ] LOCATE PDP-10-SPECIFIC CHANGES IN 'REAL.C' AND 'REAL.H'.
- [ ] IDENTIFY SUPPORTED PDP-10 FP FORMATS.
- [ ] IDENTIFY WHETHER PDP-6/KA10 TARGET PROFILE SHOULD SUPPORT HARDWARE FP, SOFTWARE FP, OR NO FP AT FIRST.
- [ ] IDENTIFY LIBGCC FP HELPER DEPENDENCIES.

### D2. DECIDE CLEANUP TARGET FOR GCC 3.2

OPTIONS:

'''TEXT
OPTION 1: PRESERVE EXISTING FP EXACTLY, ONLY DOCUMENT IT.
OPTION 2: ISOLATE FP BETTER BUT DO NOT REDESIGN IT.
OPTION 3: DISABLE/STUB FP FOR BARE DAIMON TARGET AND LEAVE LEGACY OS TARGETS ALONE.
'''

RECOMMENDATION: KEEP FP REPRESENTATION AND BEHAVIOR EXPLICIT; DESIGN OPTIONAL NATIVE FORMATS SEPARATELY.

### D3. ADD FP TESTS SEPARATELY

KEEP FP TESTS SEPARATE FROM INTEGER/BYTE-POINTER TESTS.

FOCUSED TESTS:

- [ ] COMPILE FLOAT CONSTANT
- [ ] COMPILE DOUBLE CONSTANT
- [ ] FLOAT ADD IF SUPPORTED
- [ ] DOUBLE ADD IF SUPPORTED
- [ ] FLOAT COMPARE IF SUPPORTED
- [ ] CAST INT TO FLOAT IF SUPPORTED
- [ ] CAST FLOAT TO INT IF SUPPORTED
- [ ] FUNCTION CALL WITH FLOAT ARG IF SUPPORTED
- [ ] RETURN FLOAT IF SUPPORTED

IMPORTANT: DO NOT LET FP FAILURES BLOCK CHAR/SHORT/BYTE-POINTER CLEANUP UNLESS THE TOUCHED CODE DIRECTLY AFFECTS FP.

---

## 6. PHASE E: TARGET OPTION AND TARGET PROFILE CLEANUP

GOAL: SIMPLIFY THE CURRENT TARGET SURFACE.

### E1. INVENTORY EXISTING TARGET TRIPLETS

- [ ] LIST ALL PDP-10 TARGET TRIPLETS IN 'GCC/CONFIG.GCC'.
- [ ] IDENTIFY WHICH ARE ACTUALLY NEEDED.
- [ ] IDENTIFY WHICH DEPEND ON OLD HOST/OS ASSUMPTIONS.
- [ ] IDENTIFY WHICH HAVE WORKING ASSEMBLER/RUNTIME SUPPORT.

LIKELY CURRENT LEGACY TARGETS:

'''TEXT
PDP10-*-NONE
PDP10-*-TOPS20
PDP10-*-ITS
PDP10-*-NETBSD
PDP10-*-LINUX
'''

RECOMMENDED DAIMON CLEANUP FOCUS:

'''TEXT
PDP10-*-NONE
'''

OPTIONAL FUTURE TARGET:

'''TEXT
PDP10-*-DAIMOS
'''

### E2. KEEP LEGACY TARGETS FROM CONTAMINATING THE CLEANUP

- [ ] AVOID DELETING LEGACY TARGET FRAGMENTS IN THE FIRST CLEANUP PASS.
- [ ] MARK UNSUPPORTED/UNVALIDATED LEGACY TARGETS IN DOCUMENTATION.
- [ ] KEEP DAIMON/BARE BUILD PATH SIMPLE.
- [ ] PREFER ONE ASSEMBLER FLAVOR FOR VALIDATION FIRST, PROBABLY GAS IF THAT IS WHAT THE SIMULATOR/TESTKIT PATH USES.

### E3. INVENTORY TARGET FLAGS

- [ ] LIST 'TARGET_SWITCHES' AND 'TARGET_OPTIONS' IN 'PDP10.H'.
- [ ] CLASSIFY EACH AS REQUIRED, LEGACY, DEBUG-ONLY, OR UNKNOWN.
- [ ] RECORD DEFAULT CPU PROFILE.
- [ ] RECORD PDP-6 AND KA10 OPTION DIFFERENCES.
- [ ] RECORD OPTIMIZER-SENSITIVE OPTIONS.

---

## 7. PHASE F: LIBGCC AND RUNTIME HELPER CLEANUP

GOAL: MAKE RUNTIME HELPER DEPENDENCIES EXPLICIT.

### F1. INVENTORY HELPER ROUTINES

- [ ] LIST ALL LABELS/FUNCTIONS IN 'GCC/CONFIG/PDP10/LIBGCC1.S'.
- [ ] MATCH EACH HELPER TO COMPILER-GENERATED CALLS.
- [ ] IDENTIFY INTEGER HELPERS.
- [ ] IDENTIFY SHIFT HELPERS.
- [ ] IDENTIFY MULTIPLY/DIVIDE HELPERS.
- [ ] IDENTIFY COMPARISON HELPERS.
- [ ] IDENTIFY FP HELPERS.
- [ ] IDENTIFY ABORT/TRAP DEPENDENCIES.

SUGGESTED ARTIFACT:

'''TEXT
TOOLCHAIN/GCC/CLEANUP/LIBGCC-HELPERS.TSV
'''

COLUMNS:

'''TEXT
HELPER_NAME
SOURCE_FILE
CALLED_BY_BACKEND
CALLED_BY_GENERIC_GCC
INTEGER/FP/MEMORY/CONTROL
REQUIRED_FOR_DAIMON_V1
TEST_NAME
STATUS
'''

### F2. ADD HELPER-CALL TESTS

- [ ] FORCE 36-BIT MULTIPLY HELPER IF APPLICABLE
- [ ] FORCE 36-BIT DIVIDE HELPER IF APPLICABLE
- [ ] FORCE WIDE SHIFT HELPER IF APPLICABLE
- [ ] FORCE COMPARISON HELPER IF APPLICABLE
- [ ] FORCE STRUCT COPY HELPER IF APPLICABLE
- [ ] FORCE FP HELPER ONLY IN FP TEST GROUP

## 8. PHASE G: CLEANUP REGRESSION TESTS

GOAL: MAKE THE CLEANED GCC 3.2 TREE A BEHAVIORAL ORACLE.

EVERY CLEANUP SHOULD PRESERVE OR IMPROVE THESE TESTS ON PDP-6 AND KA10.

### G1. BYTE AND CHAR TESTS

- [ ] CHAR GLOBAL LOAD/STORE
- [ ] CHAR LOCAL LOAD/STORE
- [ ] CHAR ARRAY SEQUENTIAL ACCESS
- [ ] CHAR ARRAY INDEXED BY VARIABLE
- [ ] CHAR POINTER POSTINCREMENT
- [ ] CHAR POINTER PREINCREMENT
- [ ] CHAR POINTER ADD CONSTANT
- [ ] CHAR POINTER ADD VARIABLE
- [ ] CHAR POINTER SUBTRACTION IF SUPPORTED
- [ ] CHAR FUNCTION ARGUMENT
- [ ] CHAR FUNCTION RETURN
- [ ] SIGNED CHAR COMPARE
- [ ] UNSIGNED CHAR COMPARE
- [ ] CHAR IN STRUCT
- [ ] CHAR IN PACKED STRUCT
- [ ] STRING LITERAL LOAD
- [ ] STRING LITERAL INITIALIZATION

### G2. SHORT/SUBWORD TESTS

- [ ] SHORT GLOBAL LOAD/STORE
- [ ] SHORT LOCAL LOAD/STORE
- [ ] SHORT ARRAY INDEXING
- [ ] SHORT FUNCTION ARGUMENT
- [ ] SHORT FUNCTION RETURN
- [ ] SIGNED SHORT COMPARE
- [ ] UNSIGNED SHORT COMPARE
- [ ] SHORT IN STRUCT
- [ ] SHORT IN PACKED STRUCT
- [ ] MIXED CHAR/SHORT STRUCT
- [ ] MIXED CHAR/SHORT/INT STRUCT

### G3. PACKED STRUCT AND BITFIELD TESTS

- [ ] UNSIGNED BITFIELD LOAD
- [ ] SIGNED BITFIELD LOAD
- [ ] BITFIELD STORE
- [ ] ADJACENT BITFIELDS
- [ ] BITFIELD WITH CHAR NEIGHBOR
- [ ] BITFIELD WITH SHORT NEIGHBOR
- [ ] PACKED STRUCT ASSIGNMENT
- [ ] PACKED STRUCT PASSED TO FUNCTION IF SUPPORTED
- [ ] PACKED STRUCT RETURNED FROM FUNCTION IF SUPPORTED
- [ ] SIDE EFFECTS IN PACKED FIELD INDEX EXPRESSION

### G4. ABI/CALL TESTS

- [ ] MIXED INT/CHAR ARGS
- [ ] MIXED INT/SHORT ARGS
- [ ] MIXED POINTER/CHAR/SHORT ARGS
- [ ] MANY ARGUMENTS CROSSING REGISTER/STACK BOUNDARY
- [ ] NESTED CALLS WITH SUBWORD ARGS
- [ ] RECURSIVE FUNCTION WITH SUBWORD LOCALS
- [ ] FUNCTION POINTER CALL
- [ ] SMALL RETURN VALUES
- [ ] STRUCT RETURN PATH
- [ ] VARARGS IF SUPPORTED

### G5. CONTROL-FLOW TESTS

- [ ] IF/ELSE ON CHAR COMPARE
- [ ] IF/ELSE ON SHORT COMPARE
- [ ] SWITCH ON INT
- [ ] SWITCH ON CHAR
- [ ] SWITCH ON SHORT
- [ ] NESTED SWITCH
- [ ] SWITCH WITH PACKED-FIELD SIDE EFFECT
- [ ] LOOP OVER CHAR POINTER
- [ ] LOOP OVER SHORT POINTER

PDP-6-specific G5 status (2026-12-09, V584): all nine rows pass
on base/pdp6, both integer ABIs, O0/O1/O2/Os, AAP and SIMH.
Bounded root/form reference review complete. Cross-processor checklist
remains open; see GCC-PDP6-PHASE-G5-ACCEPTANCE-20261209-V584.MD.

### G6. DATA LAYOUT TESTS

- [ ] INITIALIZED CHAR ARRAY
- [ ] INITIALIZED SHORT ARRAY
- [ ] INITIALIZED MIXED STRUCT
- [ ] INITIALIZED PACKED STRUCT
- [ ] ZERO-INITIALIZED GLOBAL DATA
- [ ] CONST DATA
- [ ] STRING TABLE
- [ ] ARRAY OF STRUCTS WITH CHAR FIELDS
- [ ] ARRAY OF PACKED STRUCTS

PDP-6-specific G6 status (2026-12-09, V585): all nine rows pass
on base/pdp6, both integer ABIs, O0/O1/O2/Os, AAP and SIMH.
Independent physical DOBJ/DXR data, BSS extent and RH18 pointer
oracle passed. Cross-processor checklist remains open; see
GCC-PDP6-PHASE-G6-LAYOUT-20261209-V585.MD.

### G7. OPTIMIZER MATRIX

FOR EACH CLEANUP PHASE BOUNDARY, RUN FOCUSED ROWS UNDER:

'''TEXT
-O0
-O1
-O2
-OS
'''

FOR EACH:

'''TEXT
PDP6
KA10
'''

DO NOT RUN FULL SWEEPS AFTER EVERY PATCH. USE FOCUSED ROWS AFTER EACH PATCH AND FULL SWEEP ONLY AFTER PHASE COMPLETION.

---

PDP-6-specific G7 and finite V54 status (2026-12-09, V586):
PASS; Phase G complete in the supported PDP6/base domain. Reused
924 natural configurations and the G5/G6 focused matrices.
Final cross-CPU matrix remains deferred; see
GCC-PDP6-PHASE-G-QUALIFICATION.MD#final.

## 9. PHASE H: OPTIMIZATION QUALITY

User-defined policy (2026-12-09, V592). For each comparable, nontrivial
benchmark case, require:

- O1 strictly faster than O0.
- O2 strictly faster than every other GCC optimization level.
- Os strictly smaller than every other GCC optimization level.

Policy clarification V1099 (2026-12-10, user direction): the above
relative rankings remain optimization goals and diagnostics, not a
per-patch rejection gate if another level improves past a level.
Absolute image size, elapsed time and stack regressions remain gates;
semantic and physical-access qualification remains mandatory. Never
withhold an absolute improvement or deliberately weaken a level to
restore a relative ranking. Record deficits and optimize the lagging
level independently. Reassess retained candidates against current
qualified code, without adding overlapping historical savings.

Policy clarification V1236 (2026-12-10, delegated user decision):

- Absolute resident image size and stack regressions remain gates.
  Actual execution regressions remain a gate. A reproducible elapsed
  time loss caused solely by changed placement may be classified
  separately and does not by itself reject an otherwise beneficial
  optimization. Prove the causal isolation on the current candidate:
  identical executed instruction sequences and semantic/physical
  effects, plus a controlled placement replay restoring the reference
  timing. For changed executed code, independently qualify its actual
  execution and show no intrinsic regression. Record all natural
  elapsed-time losses, affected cells, magnitude, proof and scope.
  An unexplained or mixed loss remains a rejection. No blanket timing
  tolerance, no production padding or artificial layout preservation.
  V1153 establishes historical evidence for V1143, not acceptance of
  its rebase onto a newer candidate.
- Valid C object accesses and pointer operations, including defined
  one-past pointer formation, and documented target extensions/ABI
  contracts remain mandatory. Do not require modulo-Y semantics for
  synthetic record member/array addressing outside those contracts
  merely because a raw encoded pointer can be manufactured. For a
  local record walker, reliance on valid object bounds requires that
  the supported layout actually ensures the relevant address sum
  stays within Y, including legal negative indices and one-past
  formation where applicable. If that proof fails, fix the lowering.
  Preserve the existing V142D bounded typed local adjustment contract
  (modulo-18-bit Y, correct P/S, preserved I/X), explicit native
  pointer constructors and raw instruction semantics. No blanket
  relaxation of synthetic controls or hardware-facing extensions.
  V1230 shows a raw record-member discrepancy only, not a defined
  C failure. Retain it as a diagnostic unless contract applicability
  is established; do not impose its general repair as a release gate.

These refinements supersede the corresponding open policy questions
in V1153 and V1230; all other V1099 rules remain in force.

Policy clarification V1709 (2026-12-11, user direction): equality
is an acceptable final relative ranking in the finite benchmark
matrix. O1 must be no slower than O0, O2 no slower than any other
GCC level, and Os no larger than any other GCC level. KCC ties
are also acceptable. Record strict wins and ties separately for
analysis, but do not require a separate justification for equality.
Near misses and ties may still suggest useful independent optimizations;
prioritize actual deficits. No tolerance for a positive deficit is
introduced. V1099 and V1236 absolute regression and semantic/physical
access gates remain unchanged. This supersedes the earlier strict
ranking/equality requirement; historical strict counts remain valid.

Policy clarification V1809 (2026-12-11, user direction): the non-strict
relative rankings are completion gates for the finite optimization
phase, not admission gates for each individual improvement. First
resolve absolute regressions; then prioritize O2 until it is no
slower than every other level. Freeze that qualified reference,
optimize Os for resident size, and reconcile any resulting O2 rank
deficits. Prefer shared optimizations where objectives agree. During
development, retain and track relative deficits; never reject an
otherwise qualified improvement solely for creating a relative
deficit. Absolute size, stack, time and correctness gates remain
unchanged. No release waiver is implied.

Use actual elapsed AAP model time for speed; instruction steps are
diagnostic only. Use TEXT+DATA+BSS in resident 36-bit words for
image size; track runtime stack/heap separately. Same source,
CPU, ABI, workload and execution boundary. Only GCC optimization
levels are compared.
G correctness remains mandatory. Reuse bound historical artifacts,
fill missing measurements and repair real optimization deficiencies.
No forced general rank guarantee for arbitrary C programs outside
the finite benchmark domain.

Initial baseline V587: 924 cells/256 groups, 176 complete matrices.
See GCC-PDP6-PHASE-H-QUALIFICATION.MD#baseline.

Current H measurement baseline (V591): all 256 GCC groups have
complete O0/O1/O2/Os timing/size data; 1024 cells. O1/O0 256
strictly faster; O2 140 strict wins, 12 ties, 104 violations; Os
119 strict wins, 41 ties, 96 violations. Tie classification
and optimization deficits remain open. See GCC-PDP6-PHASE-H-QUALIFICATION.MD#matrix.

V592 supersedes the KCC performance comparison requirement in
V587 and the corresponding open status in V591. Historical evidence
remains unchanged.

## 10. OVERALL CLEANUP COMPLETION CRITERIA

THE GCC 3.2 CLEANUP IS COMPLETE WHEN ALL OF THESE ARE TRUE:

- [ ] ALL LARGE PDP-10 LOGIC BLOCKS ARE MOVED OUT OF GENERIC GCC FILES WHERE PRACTICAL.
- [ ] REMAINING GENERIC EDITS ARE DOCUMENTED AS HOOK SITES OR COMPILER ABSTRACTIONS.
- [ ] 'GCC/CONFIG/PDP10/PORTING-NOTES.MD' EXISTS.
- [ ] 'TOOLCHAIN/GCC/CLEANUP/GENERIC-EDIT-INVENTORY.TSV' EXISTS AND IS COMPLETE.
- [ ] 'TOOLCHAIN/GCC/CLEANUP/LIBGCC-HELPERS.TSV' EXISTS AND IS COMPLETE.
- [ ] FOCUSED SMOKE TESTS PASS ON PDP-6 AND KA10.
- [ ] FULL CLEANED GCC 3.2 FOCUSED MATRIX DOES NOT REGRESS AGAINST BASELINE.
- [ ] KNOWN FAILURES ARE EXPLICITLY LISTED AND CLASSIFIED.
- [ ] THE TREE CAN STILL BUILD FROM A CLEAN CHECKOUT.
- [ ] THE BUILD PROCESS IS DOCUMENTED.
- [ ] A SOURCE PATCH/TARBALL OF CHANGED FILES ONLY IS PRODUCED.

RECOMMENDED ARTIFACT NAMES:

'''TEXT
GCC32-PDP10-CLEANUP-CHANGED-FILES-YYYYMMDD.TAR.GZ
GCC32-PDP10-CLEANUP-RESULTS-YYYYMMDD.TAR.GZ
GCC32_PDP10_CLEANUP_REPORT_YYYYMMDD.MD
'''

PER USER PREFERENCE, DOWNLOADABLE SOURCE UPDATE ARCHIVES SHOULD CONTAIN ONLY CHANGED REPLACEMENT FILES, NOT A FULL TREE.

---

## 11. RECOMMENDED IMMEDIATE NEXT WORK ITEMS

START HERE.

### WORK ITEM 1: CREATE CLEANUP DOCUMENTATION DIRECTORY

- [ ] ADD 'TOOLCHAIN/GCC/CLEANUP/'.
- [ ] ADD 'BASELINE.MD'.
- [ ] ADD 'BACKEND_INVENTORY.MD'.
- [ ] ADD EMPTY 'GENERIC_EDIT_INVENTORY.TSV' WITH HEADERS.
- [ ] ADD EMPTY 'TOOLCHAIN/GCC/CLEANUP/LIBGCC-HELPERS.TSV' WITH HEADERS.

### WORK ITEM 2: GENERATE INVENTORY AUTOMATICALLY

- [ ] WRITE 'TOOLS/PDP10-INVENTORY.SH' OR SIMILAR.
- [ ] IT SHOULD LIST MARKER HITS IN GENERIC FILES.
- [ ] IT SHOULD LIST BACKEND FUNCTIONS/MACROS.
- [ ] IT SHOULD COUNT MD PATTERNS.
- [ ] IT SHOULD NOT REQUIRE MODERN GNU-ONLY FEATURES IF THE SCRIPT IS MEANT TO RUN ON OLD SYSTEMS; BUT IT MAY BE HOST-ONLY TOOLING IF DOCUMENTED.

### WORK ITEM 3: CLASSIFY 'EXPR.C'

- [ ] MANUALLY INSPECT EVERY PDP-10 MARKER IN 'GCC/EXPR.C'.
- [ ] FILL 'GENERIC_EDIT_INVENTORY.TSV' FOR 'EXPR.C'.
- [ ] IDENTIFY EXTRACTION CANDIDATES.
- [ ] ADD FOCUSED TESTS FOR EACH BEHAVIOR BEFORE MOVING CODE.

### WORK ITEM 4: EXTRACT ONE SMALL HOOK AS PROOF OF METHOD

CHOOSE A SMALL, LOW-RISK EXTRACTION BEFORE TOUCHING THE HARDEST CODE.

GOOD CANDIDATES:

'''TEXT
MD_SIMPLIFY_UNSPEC
MD_COMPARE_AND_JUMP
DATA_PADDING IF CURRENTLY SIMPLE
'''

AVOID STARTING WITH 'EXPR.C' BYTE-POINTER ADDRESS EXPANSION UNLESS TESTS ARE ALREADY IN PLACE.

### WORK ITEM 5: RUN FOCUSED VALIDATION

AFTER THE PROOF EXTRACTION:

- [ ] BUILD COMPILER
- [ ] RUN TRIVIAL SMOKE TESTS
- [ ] RUN AFFECTED FOCUSED ROWS ON PDP-6 AND KA10
- [ ] COMPARE ASSEMBLY IF SEMANTIC EXECUTION IS NOT AVAILABLE
- [ ] RECORD RESULT IN 'TOOLCHAIN/GCC/CLEANUP/RESULTS.MD'

---

## 12. DO-NOT-DO LIST

- [ ] DO NOT REMOVE A GENERIC PDP-10 ABSTRACTION JUST BECAUSE IT LOOKS UGLY.
- [ ] DO NOT MOVE COMPILER-WIDE LAYOUT CONCEPTS BLINDLY INTO 'PDP10.C' IF GENERIC CODE NEEDS THEM.
- [ ] DO NOT RUN FULL SWEEPS AFTER EVERY SMALL CLEANUP PATCH.
- [ ] DO NOT TRUST COMPILE-ONLY SUCCESS FOR BYTE/CHAR/PACKED-FIELD CHANGES.
- [ ] DO NOT MIX FLOATING-POINT CLEANUP WITH BYTE-POINTER CLEANUP.
- [ ] DO NOT LET TOPS-20/ITS/NETBSD LEGACY TARGET SUPPORT COMPLICATE THE DAIMON BARE TARGET PATH.
- [ ] DO NOT REPLACE KCC AS ORACLE. KCC REMAINS THE CORRECTNESS BASELINE.
- [ ] DO NOT CREATE SOURCE UPDATE ARCHIVES CONTAINING FULL TREES; USE CHANGED REPLACEMENT FILES ONLY.

---

## 13. SUCCESS DEFINITION

THIS PROJECT SUCCEEDS IF THE CLEANED GCC 3.2 PDP-10 TREE BECOMES A STABLE, DOCUMENTED REFERENCE WITH:

'''TEXT
1. PDP-10 POLICY CENTRALIZED IN GCC/CONFIG/PDP10.
2. REMAINING GENERIC COMPILER CHANGES SMALL AND DOCUMENTED.
3. FOCUSED REGRESSION TESTS COVERING EVERY RETAINED ABSTRACTION/HOOK.
4. NO REGRESSION AGAINST THE CURRENT WORKING GCC 3.2 PDP-10 BEHAVIOR.
5. KCC-GREEN TESTKIT RETAINED AS SEMANTIC ORACLE.
'''

## KA10 preparation and shared halfword reduction (2026-12-17)

KA10 emulator adaptation continues independently. Do not use PDP6
prices as KA10 timing costs. Existing architecture/tuning selection
and cost hooks retain their semantics: the Type 166 speed and block
predicates require TARGET_166, local addressing and explicit 166
tuning (or native 166 architecture without an explicit tune); speed
prices exclude Os. KA10 still uses legacy generic cost fallbacks.
The D-compatible base/KA10 ABI is unchanged; native KA10 floating
code generation remains separate.

Testkit e681a32f extends existing architecture and pattern-cost
regressions. 162 selection cases and 24 option rejections, 24
pattern profile combinations (including mixed arch/tune), 12159
Type 166 memory schedules, 32 existing PDP6 ABI guests and 24
base/KA10 ABI guests (both integer ABIs, all four optimizations) pass.
Evidence HOME/tmp/gcc-ka10-preparation.rkiX7EA3.

The first isolated RAM reduction reuses the already implemented
HRRE low-half sign extension for optimized KA10 in sign_extendsi.
Change both its printer and length attribute; leave O0, other CPU
profiles, legality rules and all timing constants unchanged.
Candidate 7a964101 is published on ka10-integration, not master.
Build privately from c118d416; candidate cc1 SHA256
58fc818fc85112cd18bc2b588241960fb083928ffe5cd2e6e1284f193de144ee.

114 existing runtime/narrow/halfword/bitfield/promotion C sources,
KA10 O2/Os and 71/72-bit integer ABI: all 456 compile, 432 have
unchanged assembly, 24 change across six source files. Every
changed object has smaller text with unchanged data/BSS; 48/48
baseline/candidate SIMH guest executions pass. Existing dxrcheck
confirms a summed reduction of 40 resident words (across profiles,
not a single image). The 252 control profiles for other CPUs and
KA10 O0 are byte-identical. No timing or peak-stack acceptance
claimed. The initial incomplete include-path attempts and legacy
DXR reader rejection are retained in the evidence directory; the
final comparisons use the existing testkit support include paths
and current dxrcheck. See testkit GCC-KA10-HALFWORD.json and
HOME/tmp/gcc-ka10-halfword.u4iDo3Iq. No master merge or live install.

### Adjacent halfword extension elision (2026-12-17)

Reuse the existing pre-shortening same-AC proof for KA10: a
following unsigned halfword conversion overwrites all bits changed
by UNSPEC_SIGN_EXTEND 18. Retain all original liveness, frame,
width and adjacent-instruction guards. The existing backward
proof can then remove the surviving zero extension if the original
definition (e.g. HLRZ) already proves it redundant. Only one
predicate is changed; no new timing prices. Candidate d130ba8e
on ka10-integration. The 114-source 456-profile KA10 comparison
is unchanged from 7a964101. Eight historical packed/record/scalar
fixtures at O0/O1/O2/Os and both integer ABIs: 52 unchanged, 12
smaller; all 24 changed baseline/candidate SIMH guests pass.
Six words saved per packed-named optimized profile and four per
packed-union-width optimized profile: 60 summed resident words,
unchanged data and BSS. Existing detached RTL runner extended
with explicit compiler hash, current generated instruction enum
and KA10 before/after mode; 336/336 context/length checks per
compiler, preserving live seed output. No timing or peak-stack
acceptance, no live install.

Other CPU controls: 318 byte-exact of 320; two pre-existing
KL10 O0 ICEs in packed-union-width put_3, both integer ABIs.
Confirmed on c118d416, 7a964101 and this candidate at
pdp10_print_operand_address:6744 (PLUS(MEM(PLUS(REG14,1)),1)).
This compiler defect takes priority before further optimization.
No claim of a complete cross-CPU pass. Evidence
HOME/tmp/gcc-ka10-extension.rQRxwDem, appended manifest entry
adjacent_extension_elision in GCC-KA10-HALFWORD.json.

## Extended KL10 packed-access repair (2026-12-17)

The O0 put_3 ICE from the KA10 preparation controls is reproduced
in final output with a nested memory address plus one word. GDB
and initial/reload RTL show the unsplit crossing store reaches
movsi alternative 10: the legacy extended printer tries to add an
offset to the indirect MEM, rejected by the legitimate address
predicate. The existing physical scalar coordinate walker and
early packed full-word store expander excluded extended mode.

Reuse the coordinate walker for proven word-addressed scalar
indirect and memory-resident parameter roots and constant
volatile scalar positions. Preserve all original guards for
non-word roots and register aggregates. Early crossing store
expansion preserves the complete section-qualified address,
not local HRRZ truncation. For a tagged symbolic global pointer
strip the selector using the existing global relocation helper.
The two-word byte-pointer printer now uses the existing raw
DAS pair literal syntax rather than .long inside brackets.
No assembler extension, late printer workaround or added
forced-register path. Candidate 5cf51fb3, branch kl10-packed-access,
based on master c118d416, not merged or installed.

The existing global record runner adds the original packed union
fixture and independent physical-word boundary fixture (field
positions 9/18/27, section edges 5/6/7, guard words). Both integer
ABIs and O0/O1/O2/Os, SIMH and KLH10: all 16 new profiles pass
(32 guest runs); the eight existing profiles pass too (48 total
guest runs). Six related global suites pass; three old suites
fail on both baseline and candidate due to obsolete DAS -B or
DOBJ1/2-only object readers confronted with DOBJ3. 384 focused
controls: 360 byte-identical assembly, 24 formerly failed
compilation/assembly now assemble. The packed-convert eight
profiles pass both models.

Packed-named reveals an additional by-value argument problem:
with isolated literal syntax repair, all eight profiles fail at
11; with this candidate, they advance to fail_id 13 (param_1
argument, return 1). Both models reproduce both results. The
original block-copy loop contains plain word addresses from
XMOVEI used by LDB/DPB and IBP. Investigate actual extended
BLKmode argument copying next; not a complete packed ABI pass.
No merge, runtime migration, host installation or emulator
modification. See GCC-KL10-PACKED-ACCESS.json, evidence
HOME/tmp/gcc-kl10-indirect.ZSnGDcFg and
HOME/tmp/pdp10-global-record-v56p-9d84xx94.

### Extended byte-counted BLKmode copies (2026-12-17)

The remaining packed-named failure at by-value argument copying
is resolved by candidate 42ed0acc on kl10-packed-access. The
existing pdp10_block_copy_byte_pointer helper materialized frame
word addresses but only installed local byte selectors. Extended
word addresses now receive global selector 070 using the existing
convert_global_pointer implementation; native 9-bit selectors and
the full 30-bit address are preserved. The independent physical
copy test also identified native 18-bit selectors 075/076 as
requiring the existing 18-to-9 conversion: the loop count is in
9-bit storage units, not halfwords. A word-only correction failed
the halfword copy guard test. The final candidate passes all
three pointer cases, preserving source and unaffected destination
words over real section boundaries. No new copy loop or ABI.

The existing global record runner includes packed-named, packed-
convert and a physical block-copy fixture in addition to its
previous cases. All 48 guest profiles pass on SIMH and KLH10
(96 executions), including eight formerly failing named profiles
and eight physical block profiles (both integer ABIs, O0/O1/O2/Os).
376/384 comparison profiles are byte-identical assembly versus
5cf51fb3; only the eight affected KL10 named-record profiles change.
This closes the observed by-value failure, not complete extended
ABI qualification. The three historical DAS/DOBJ test-interface
blockers remain. No master merge or live install; no timing model
or emulator changes. See GCC-KL10-PACKED-ACCESS.json and
HOME/tmp/gcc-kl10-block.H1VxBDZV,
HOME/tmp/pdp10-global-record-v56p-pwitejav.

### KL10 correctness consolidation (2026-12-17)

The three previously blocked regression runners now pass. The
observed object magic is DOBJ2A (not DOBJ3), the existing DOBJ2
record layout with integer ABI metadata. The shared test oracle
accepts DOBJ1A and DOBJ2A, checks the ABI field against its magic,
and checks the original relocation tuples and linked words.
Untagged DOBJ1/2 remain supported. DOBJ3 is a distinct format.
Use the current DAS -K strict mode, requiring the actual diagnostic
rather than treating a rejected obsolete option as success.
The reader regression passes 36 tool calls and invalid ABI header
controls. No assembler or linker change. Testkit b0c153aa.

P10X1: five dual-model profiles, all pass; packed symbolic 17280
data relocations and linked words; wide packed 14472 data words,
64 code relocation checks, 16 extreme displacement cases and 16
impossible-displacement rejection cases, four dual-model profiles.
All nine related global/extended suites pass, including the 48
record profiles (96 guest runs) qualified previously.

Private compiler source matches all 1904 tracked paths of 42ed0acc.
Retain the existing runtime archives: 81 canonical target file
hashes identical to the earlier live-runtime replay, 32 library
ABI links and 64 AAP/SIMH runs (45 rows per guest) pass.
Fast-forward master c118d416 to 42ed0acc and publish. Both
KL10 correctness commits are included; the KA10 optimization
branch d130ba8e is not merged. Evidence
HOME/tmp/gcc-kl10-consolidation.ilm1UveV; see master_consolidation
in GCC-KL10-PACKED-ACCESS.json. No host publication, runtime
migration or timing qualification. OpenBSD remains deferred.

### Native KL10 correctness publication and KA10 branch refresh (2026-12-17)

Publish only cc1 from master 42ed0acc on Alpine, Basilisk and Android.
Use the prior atomic install helper with saved previous binaries and
rollback on failed comparison (doas privilege path on Basilisk if
needed). The exact previously qualified Alpine candidate is reused;
Basilisk and Android reproduce all 1904 source paths, 81 private
canonical target files and 58 private runtime/assembly files.
The full existing global record suite passes 48 profiles on both
SIMH and KLH10 on each host (96 guest runs per host); both remote
workers reproduce all 144 DOBJ/P10X1/map files from Alpine.
The first remote test package omitted the existing KLH10 helper;
add the exact committed helper and repeat successfully before
publication. Post-install 81 canonical target file hashes match
on each host, and all 81 live runtime/assembly files per host are
unchanged. No runtime replacement or OpenBSD contact.

Merge master 42ed0acc into ka10-integration (15532948), not the
reverse. Private combined build matches all 1904 tracked source
paths. All 520 KA10 profiles (456 broad and 64 packed) reproduce
the previous candidate's assembly byte-for-byte; 336 existing RTL
context checks pass. The 48 KL10 record profiles pass both models,
all 144 target artifacts identical to master. Publish the separate
branch; no KA10 optimization installed or merged to master. The
existing decimal-constant warnings in C corpus fixtures are not
compiler build failures. Timing and peak-stack acceptance remain
deferred to the independent KA10 emulator work. Evidence
HOME/tmp/gcc-kl10-native.wD5l6Yzj; manifests
GCC-KL10-PACKED-ACCESS.json and GCC-KA10-HALFWORD.json.

### KA10 optimization campaign: typed pointer half merge (2026-12-17)

Treat KA10 as a full independent optimization campaign comparable
to PDP6 (order of 100 or more individually justified commits, not
a commit-count quota). Reuse prior fixtures, policy, size and timing
acceptance practices. Correctness first, RAM then speed. Keep
model-specific timing changes separate until the independent KA10
emulator adaptation is qualified. Do not copy Type166 prices.

Candidate daf89dd2 reuses the whole-SET HLL representation after
pre-KI10 typed IBP carry correction, only for KA10 Os. The broad
O1/O2/Os enablement was rejected: six observed O1/O2 profiles grow
by two text words. Of 1506 profiles (251 sources, two integer ABIs,
O1/O2/Os), 1488 compile; 18 profiles are three unsupported KCC
inputs on both sides. Narrowed replay matches the broad Os output
and original O1/O2 output exactly. 14 Os profiles shrink, two
change without size change; sum -80 object text words, unchanged
data/BSS, no observed size growth. Eight affected profiles are
compile-only fixtures; 16 before/after SIMH guest runs of the
eight executable profiles pass. Reuse existing typed-wrap oracle:
4869 raw pointer cases per profile, 12 broad/baseline profiles
(58428 checks). The final Os probe assembly is exact to the two
executed broad Os profiles (9738 checks). No timing or peak-stack
acceptance.

Other CPU and KA10 O0 controls: 164 byte-identical of 176; 12
pre-existing base/PDP6 Os ICEs, decrement-pointer, increment-pointer
and runtime-byte-pointer-diff, both integer ABIs. Exact diagnostic
reproduced on master 42ed0acc, 15532948 and new candidate:
extract_insn rejects symbolic byte-pointer CONST AND 0777777.
Fix this compiler defect before further optimization. No claim
of a complete control pass. Candidate separate on ka10-integration.
Evidence HOME/tmp/gcc-ka10-typed-size.4igkzczk and
HOME/tmp/gcc-ka10-typed-pointer.MRi3K1QY; manifest
GCC-KA10-HALFWORD.json.

### Local symbolic narrow pointer coordinate repair (2026-12-17)

The typed pointer campaign exposed an existing invalid RTL AND of
a symbolic byte pointer CONST and the Y mask. Reuse the word36
symbolic decomposition to recover the relocatable word coordinate
without P/S; fold numeric constants and materialize other operands
before generating the register-input AND. The existing proved
selector and local addressing guards remain unchanged.

The original twelve Os ICEs extend to O1/O2: 36 of 72 focused
profiles failed on master 42ed0acc (three existing fixtures, base/
PDP6, both integer ABIs and three optimized modes). All 36 now
compile and assemble; the other 36 have identical assembly,
including all 24 KA10 controls. Increment/decrement remain codegen
fixtures; runtime-byte-pointer-diff passes all 24 SIMH and 16 AAP
guest runs. The first detached replay used SIMH HALT wording for
AAP; final replay checks the correct backend-specific HALT.
The existing strict testkit sweep passes 24 selected cells; all
81 canonical target file hashes match. Source identity checked
across 1904 paths. Publish master 805cbb5a. Merge into the separate
KA10 candidate 796fe80a; all 1488 prior supported KA10 profiles
reproduce assembly exactly, 18 KCC-only inputs still rejected,
336 RTL context checks pass. No new test gate, live installation,
stack or timing qualification. Evidence HOME/tmp/gcc-narrow-coordinate.ooAto8Dq,
manifest GCC-KA10-HALFWORD.json.

### Native symbolic pointer repair publication (2026-12-17)

Native cc1 builds of master 805cbb5a on Basilisk and Android
reproduce all 1904 tracked source hashes, 81 canonical target
files and 58 private runtime/assembly files. Reuse the three
existing pointer fixtures with the unchanged live runtime:
72 compile/assemble profiles, 36 former ICEs repaired, 36
unchanged, 40 SIMH/AAP guest runs per host. All 144 assembly
and object hashes match the qualified Alpine reference.
Publish only cc1 on those two hosts, retain previous binaries
and all 81 live runtime/assembly files. Post-install 81 canonical
files exact per host. Alpine candidate is already qualified but
publication command was blocked by the tool safety check; live
Alpine remains 42ed0acc. No attempt to bypass the block.
No OpenBSD, runtime, timing or emulator modifications. KA10
optimization branch remains separate at 796fe80a. Evidence
HOME/tmp/gcc-coordinate-native.qZ7yInDP, native_publication in
GCC-KA10-HALFWORD.json.

### KA10 typed residual CSE (2026-12-17)

Reuse the local native9 residual REG_EQUAL producer and the existing
CSE fold for KA10 Os in candidate b9b7900d. Keep the original
selector, residual length, nonoverlap and local address guards. The
CSE expiry/register-pressure heuristic and Type166 timing prices
are unchanged. 251 sources, 502 profiles: 478 byte-identical
assembly, six identical unsupported KCC input diagnostics, 18
changed objects, of which 16 shrink (326 text words in total).
All data/BSS sizes unchanged. Sixteen changed profiles pass both
compiler guest runs (32 runs); 14 shrink, giving 306 independently
measured linked resident words across separate profiles. The other
two smaller profiles are kcc-packed-tag-layout-v61j, not qualified
for GCC in COMPILER_MATRIX.tsv. They return 2/fail_id 1 with both
compilers; their 20-word reduction is excluded from semantic savings.
Investigate that pre-existing packed-tag failure before further
optimization. Existing typed-wrap oracle 19476 checks (four
profiles), residual-CSE companion 16 guest profiles, other CPU
and optimization controls 414/414 byte-identical. No timing or
peak-stack acceptance; candidate branch only. Evidence HOME/tmp/gcc-ka10-residual.7feHOcHn,
manifest GCC-KA10-HALFWORD.json.

### Qualified packed tag completion (2026-12-17)

The previously unqualified packed-tag-layout fixture revealed a
front-end defect: finish_struct copied the final fields, alignment
and language metadata to forward-declared qualified variants, but
not TYPE_PACKED. The target then selected a word coordinate for
const/volatile variants of a continuous packed record and emitted
the wrong static constructor representation. Propagate TYPE_PACKED
in the existing completion loop, not a target-specific workaround.
The original two five-byte records occupy three words instead of
four; all 24 focused profiles pass (40 SIMH/AAP guest runs, both
integer ABIs, O0/O1/O2/Os, base/PDP6/KA10). The previously no_test
fixture now has twelve active semantic matrix cells for these
architecture/family combinations; strict runner 12/12 passes.
All 81 canonical target file hashes match. Publish master 6f388a23.
Merge into ka10-integration c814613e. All eight KA10 fixture
guest profiles pass. The corrected fixture's complete KA10 branch
saves two linked resident words per Os integer ABI versus corrected
master; four words summed, not an isolated CSE measurement. The
former incorrect 20-word result remains excluded. All 16 previously
qualified changed CSE profiles reproduce exact assembly. Composite
reference comparison (b9b7900d Os, 796fe80a O0/O1/O2): 1976 of
2008 profiles byte-identical, only the eight packed-tag profiles
change, 24 identical unsupported-input diagnostics. Full KL10
record suite 96/96 guest runs, 144 exact DOBJ/P10X1/map artifacts.
Both private builds match 1904 tracked source paths except the
intended c-decl.c change. No live installation or timing changes.
Evidence HOME/tmp/gcc-packed-tag.86WBQjw0, manifest GCC-KA10-HALFWORD.json.

### KA10 bounded frame address rematerialization (2026-12-17)

Reuse the PDP6 CSE and reload experiments, one candidate at a time.
Expiring exactly two-step typed residual equivalences at basic-block
boundaries for KA10 Os passes the existing 19476 synthetic checks
but increases four profiles by 30 text words; reject. Inspection
of the companion shows repeated reconstruction without elimination
of its saved registers. Unrestricted virtual frame/argument EA
rematerialization saves 106 words in aggregate but grows four
profiles (18 words each for packed memory home, 3 each for packed
word root). The RTL dumps show frequent reuse of the address.

Separate shape recognition from profitability at the initial
reload equivalence admission. For KA10 Os require exactly one set
and at most three references including definition; leave PDP6
policy and subsequent elimination unchanged. Candidate b0919093.
Reuse 251 natural sources plus nine additional exact source-hash
matched Phase H fixtures. 520 profiles: 484 exact assembly, six
unchanged unsupported input diagnostics, 30 changed (20 smaller,
ten size-neutral). All 60 before/after SIMH guest runs pass,
124 linked resident words saved in total, data/BSS unchanged.
No observed text growth. Peak stack and timing remain unqualified.
Other CPU/opt controls 680/690 exact; ten KL10 ICEs also occur
with exact diagnostics on corrected master 6f388a23 and prior
KA10 candidate: packed-memory-home-v867 all eight profiles
(expand_expr:12242), packed-param-array-v189 O0 both ABIs
(pdp10_expand_packed_word_store_at:16824). Investigate these
existing compiler defects before further optimization. No runtime,
emulator, master or live installation change. Evidence
HOME/tmp/gcc-ka10-frame-remat-limited.Y01OrPnN, rejected candidates HOME/tmp/gcc-ka10-expire.iOCYE6I8
and HOME/tmp/gcc-ka10-frame-remat.dBtV42Qj. Manifest GCC-KA10-HALFWORD.json.

### Extended dynamic packed scalar coordinates (2026-12-17)

Repair the dynamic packed scalar path before reload. In extended
mode admit a proved word-addressed root and integral C-byte stride,
retaining separate constant bit and dynamic word/byte coordinates.
Use the existing physical slice expansion, preserving full section
addresses and volatile accesses. Do not select the local even-field
optimization. The first candidate reached that local-only RTL
pattern at Os; after restricting it, all eight packed-param-array
profiles pass SIMH and KLH10 (16 runs). The two original O0 ICEs
are gone; register this fixture in the existing global record
runner. No change to the extended packed-record pointer ABI.

Of 720 focused CPU/optimization controls, 696 are byte-identical
(including all 600 non-KL10 profiles), two former ICEs compile,
14 change, eight retain the packed-memory-home ICE. Six changed
param-array profiles pass; the eight changed packed-double-words
profiles still return 1/fail_id=1 on both old and new SIMH images.
These are not semantic passes. The double fixture fails before its
changed dynamic prefix/suffix accesses; investigate its unaligned
72-bit layout separately. The packed-memory-home ICE originates
at address-taking of an embedded 54-bit record at bit 9; a plain
word pointer loses the byte coordinate. Repair the coherent extended
continuous aggregate pointer representation before qualifying it.
Do not remove the abort or round the subobject address.

Publish master 6f693252 and merge into ka10-integration 7a5d319d.
The expanded global record runner passes 112 guest runs per compiler
(56 profiles, two models), all 144 prior artifacts exact and all
168 master/KA10 combined artifacts identical. The previous 520
KA10 profiles replay as 514 exact and six identical unsupported
diagnostics. Both private builds match all 1904 source paths
except the intended expr.c change. No runtime, emulator, timing
or live publication. Evidence HOME/tmp/gcc-kl10-packed-home.6y2nctOb, manifest
GCC-KA10-HALFWORD.json.

### Extended physical D-format pair transfer (2026-12-17)

Reuse the local physical pair expansion for sectioned D-format
fields in proved word-addressed enclosing objects. Keep aligned
word pairs on the prior path; admit both fixed crossing positions
and dynamic integral byte strides. Preserve the two raw limbs
and neighboring fields, including volatile accesses. Do not admit
continuous record pointer roots until their byte-coordinate ABI
is repaired. No SCmode or DImode extension in this change.

The eight packed-double-words profiles now pass both SIMH and
KLH10, as do all eight packed-pair-access profiles (independent
bitwise physical layout oracle, variable 99-bit record stride).
Initial fixed-position expansion was insufficient for the latter;
reuse dynamic physical residual coordinates. The two-million-step
limit was insufficient at O0/O1, so the existing record runner uses
ten million steps specifically for this long oracle. Register
both existing fixtures. Also pass 24 profiles of mixed-pair,
mixed-pair-words and volatile-pair (48 additional guest runs).

Of 1104 controls (23 sources, six architecture selections, both
integer ABIs, four optimizations), 1048 have exact assembly,
including all 920 non-KL10 profiles. Of 48 changed KL10 profiles,
40 pass both models; eight packed-param-pair profiles remain
blocked by the pre-existing undefined xblt symbol at link time,
reproduced on old and new compilers. Investigate EXTEND/XBLT
emission before more optimization. Eight packed-memory-home ICEs
remain at the same abort (source line shifted 12263 to 12280).
The continuous double fixture is unchanged by the final candidate
and remains unqualified.

Publish master 0a86a26d and ka10-integration 21a476c5.
Both private builds match 1904 source paths except expr.c.
Expanded record suite passes 144 guest runs per compiler, 168
prior artifacts exact, all 216 master/KA10 artifacts identical.
81 canonical files exact; prior 520 KA10 profiles reproduce 514
exact outputs and six unchanged unsupported input diagnostics.
No runtime, emulator, timing or live installation. Evidence
HOME/tmp/gcc-kl10-packed-double.hKaZrP4z, manifest GCC-KA10-HALFWORD.json.

### Architectural XBLT descriptor emission (2026-12-17)

GCC emitted `extend AC,[xblt]`. DAS intentionally interprets a
lone literal name as a symbol (see DAS.SIXMD); the independent
KL10B ISA oracle already uses EXTEND descriptor opcode 020.
Emit `extend AC,[020000000000]` as the absolute 36-bit descriptor,
not an ordinary instruction mnemonic or unresolved symbol. No
DAS lookup table expansion or RTL memory-effect change is needed.
The eight packed-param-pair profiles now assemble, link and execute
successfully on SIMH and KLH10 (16 guest runs). Add the existing
fixture to the global record runner and adjust the existing BLT/
XBLT RTL check to the new spelling (four checks pass).

Of 1104 controls, 904 assembly outputs are exact; 144 differ
only in MD line-number comments and have byte-identical objects.
48 differ solely in the descriptor and MD comments, eight old
packed-memory-home ICE diagnostics remain exact. The additional
40 descriptor profiles are five local native9 frame fixtures; all
link but return 1/fail_id 1 before the value-parameter path because
the oracle requires local P/S/Y encoding and discards section bits.
These are not extended ABI semantic passes. Do not change their
local reference calculation to qualify extended code.

Master e9b99f16 and KA10 3eed54d3 published. The initial
private combined MD copy was incorrect (lost KA10 patterns);
reject its results, apply the exact patch to the KA10 MD and
rebuild. Source identity checked across 1904 paths per compiler,
only the intended MD file differs. Final combined replay: 468
exact assembly outputs, 46 MD-comment-only changes with exact
objects, six unchanged unsupported diagnostics. Both compilers
pass 160 registered guest runs, 216 prior artifacts unchanged,
240 artifacts identical between compilers. All 81 canonical target
files exact. Remaining continuous-record pointer ABI (packed
memory home and continuous double) stays open. No DAS, runtime,
emulator, timing or live installation change. Evidence
HOME/tmp/gcc-kl10-xblt.djFQItdn, manifest GCC-KA10-HALFWORD.json.

### Architectural XBLT descriptor (2026-12-17)

Emit EXTEND AC,[020000000000] in the XBLT pattern. Opcode 020
occupies the high nine bits of the descriptor; DAS correctly treats
a lone xblt mnemonic in a literal as a symbol. No assembler table
expansion or RTL memory-clobber change is needed. Eight prior
packed-param-pair link failures now pass both guest models; register
the existing fixture in the record runner. Four BLT/XBLT RTL
checks pass. Of 1104 controls, 904 exact assembly, 144 MD comment
changes with exact objects, 48 descriptor-only changes, eight exact
pre-existing ICE diagnostics. The other 40 changed profiles use
five local-only frame-native9 fixtures. Their raw P/S and 18-bit Y
oracles are not valid for extended addresses. Private copies using
independent OWGBP selector 070+residual and 30-bit address oracles
pass all 40 profiles on both guest models; preserve the historical
local fixtures unchanged.

Master e9b99f16 and KA10 3eed54d3 published. Initial combined
snapshot incorrectly copied the entire master MD; discard those
results, patch only XBLT into the KA10 MD and rebuild. Final sources
checked against 1904 paths per compiler. Both expanded suites
pass 160 guests, all 216 prior artifacts unchanged and 240 exact
between compilers. 81 canonical target files exact. KA10 replay
468 exact assembly, 46 MD-comment-only changes with exact objects,
six identical unsupported-input diagnostics. No DAS, runtime,
emulator, timing or live installation change. Remaining continuous
aggregate pointer ABI and packed-memory-home ICEs are open.
Evidence HOME/tmp/gcc-kl10-xblt.djFQItdn, manifest GCC-KA10-HALFWORD.json.

### Extended continuous packed record ABI (2026-12-17)

Use the existing native9 pointer representation for continuous packed
records also in extended mode: OWGBP selector 070..073 plus the
30-bit word address. Named allocations and parameter memory homes
retain physical word origin. Preserve indirect byte slots, signed
record strides, scalar and D-format pair slices, including a field
at relative bit zero in an unaligned record. No change to local ABI.

The initial ABI candidate fixed eight packed-memory-home ICEs,
continuous double and continuous pointer tests, but aggregate return
was still wrong. Debugger shows the actual path is expand_return's
operand_subword_force/extract_bit_field loop, not emit_group_load.
Evaluate the lvalue address once, reuse physical scalar slices and
keep the existing register return justification. Share the native9
physical origin decoder with indirect field accesses. For named
word-origin memory homes use constant slices rather than decoding
the address as an OWGBP. The first return candidate fixes direct
indirect copy but exposes optimized by-value return failure in
the broader fixture; the word-origin path fixes it. No scratch
record allocation is introduced by this repair.

The final continuous-record fixture covers all four byte slots,
static pointers, signed pointer differences, void roundtrip,
D-format fields, assignment, indirect/array/nested-field return,
by-value parameter return and single evaluation of postincrement.
All eight profiles (both integer ABIs, O0/O1/O2/Os) pass both
models. Register four existing/new fixtures in the KL10 runner.
Master b336380f and KA10 79fd50f8 published. 1104 controls:
1072 exact (all 920 non-KL10), eight former ICEs compile, 24
changed KL10 outputs. Final 184 KL10 outputs are identical to the
previous private ABI candidate. 514 supported KA10 outputs and six
unsupported diagnostics exact. Both branches pass 224 registered
guest runs, 240 prior artifacts unchanged, all 336 exact between
branches; 81 canonical target file hashes unchanged. Source
identity checked across 1904 paths each, four intended changes.
Eight wide-grid profiles are still unqualified: minimal-link
memcpy dependency missing on baseline and previous candidate;
final output unchanged against that candidate. This is not a
semantic pass. Rebuild extended modules exchanging continuous
record pointers before using the repaired ABI together. No live
installation, runtime migration, emulator or timing modification.
Evidence HOME/tmp/gcc-kl10-continuous.dlAl03G5, manifest GCC-KA10-HALFWORD.json.

### Extended partial wide packed fields (2026-12-17)

Resolve the wide-grid fixture's normal memcpy dependency with the
ABI-selected existing freestanding libp10c archive (driver lookup
freestanding/libp10c.a); do not introduce a replacement routine.
The eight baseline KL10 profiles now execute but all fail the
independent physical word check at fail_id 103 (37-bit field).
The generic bitfield fallback lacks the physical byte coordinate.
Admit packed DI fields 37..71 bits to the existing physical slice
recognizer, including aligned-relative partial fields, dynamic
word/byte coordinates, volatile accesses and constructor stores.
Dispatch wide dynamic positions to the existing wide helper. Keep
full 72-bit integer pairs and SCmode outside this extension.

All eight wide-grid profiles pass both models, including six field
widths (37,45,52,53,70,71), signed and unsigned, raw storage guards,
assignment results, constructor and by-value parameter tests.
Register the existing grid in the record runner with its ordinary
library dependency. Wide-field and wide-transactions also pass all
eight profiles each; these 24 changed profiles all pass both models.
Static bitfield initializer test passes eight profiles; bitfield
words and watch each pass six, but four O0 profiles are still wrong
with identical baseline/candidate assembly and fail_id (194 native71,
162 raw72). Generic unaligned insertion for unpacked 52-bit fields
emits HRRZ/TLO/DPB with a local pointer and loses the section. These
are separate open compiler defects, not passes or regressions.

Master d3eca481 and KA10 e9db5a90 published. 1104 controls:
1080 exact (920 non-KL10), 24 changed and semantically passed.
514 KA10 outputs and six unsupported diagnostics exact; 81 canonical
files exact. Both branches pass 240 registered guest runs, 336 prior
artifacts unchanged, all 360 exact between branches. Source identity
checked across 1904 paths each, only expr.c differs. The archive use
is a bounded guest link test, not general extended libc qualification.
No runtime, emulator, timing or live installation change. Evidence
HOME/tmp/gcc-kl10-wide-grid.evCZUsuB, manifest GCC-KA10-HALFWORD.json.

### Extended unpacked partial wide bit-fields (2026-12-17)

Admit actual 37..71-bit DI bit-fields in the existing physical
coordinate walker even when the containing record is unpacked.
The old generic insert path used local byte-pointer construction
and lost the global section at O0. Preserve the word origin and
physical slices, without broadening full-width DI pair admission.
Seven added lines in expr.c; no new runtime function.

The four previously failing O0 profiles are repaired. Existing
wide-bitfield-words, wide-bitfield-watch and wide-bitfield-static
fixtures each pass eight profiles on both guest models (48 runs).
Register the three fixtures in the existing global record runner.
1296 controls: 1280 byte-identical (all 1080 non-KL10); the 16
changed KL10 word/watch profiles pass both models. All 514 prior
KA10 outputs and six expected unsupported diagnostics exact.
81 canonical target file hashes exact. Both branches pass the
expanded 288 guest runs each, all 360 prior artifacts unchanged
and all 432 exact between branches. Verify 1904 source paths
per private build; only expr.c differs. Publish master 7e60d6bf
and ka10-integration 6f00d6ee. No runtime, emulator, timing
or live installation change. This closes the enumerated unpacked
wide-field O0 failures, not universal extended compiler qualification.
Evidence HOME/tmp/gcc-kl10-unpacked-wide.zEPneecH, manifest GCC-KA10-HALFWORD.json.

### Halfword immediate recognition (2026-12-18)

The Basilisk GCC sweep recorded four compile ICEs: TRO.c and
immediate.c, both PDP-6 and KA10, gcc-base-o2. In each case combine
recognized *pdp10_replace_lh for the RTL (x & RIGHT_HALF) | C with
a right-half constant. The L constraint was checked only at reload;
no legal alternative existed, causing find_reloads at reload.c:3548
to abort. Require the existing pdp10_const_ok_for_letter_p(C, 'L')
helper in the recognition condition, as in the matching peephole.
The HRLI fold remains available for a true left-half replacement;
ordinary right-half OR after promotion uses the existing zero/sign
extension and OR patterns. No target, optimization or reload bypass.

The new gcc-halfword-constant.c semantic matrix fixture tests unsigned
and signed promotion, left-half replacement and mixed-half constants
with literal expected values. The previous compiler fails both base
O2 cells with the original ICE. The patched compiler passes all 84
selected PDP-6/KA10 SIMH cells (original codegen tests, new fixture,
narrow-register and constant-halfword-store controls), 8 AAP PDP-6
cells and 24 KI10/KS10 SIMH fixture cells on Charybdis. A native
Basilisk build passes the exact four archived ICE cells plus all
20 PDP-6/KA10 SIMH fixture cells. For the base O2 reproducer, HRLI
is retained for the genuine left-half constant and IORI follows
halfword extension for right-half constants.

Private evidence: Charybdis HOME/tmp/gcc-halfword-reload.JyEj00ok
and Basilisk HOME/tmp/gcc-halfword-reload.v769BDuR. Both native
candidate compilers were tested in private prefixes with existing
runtime archives. The active Basilisk sweep retains its installed
compiler; no live publication, full matrix rerun or timing qualification.

### GCC loop and logical shift policy (2026-12-18)

The 14 Basilisk SIMH policy_fail cells were false positives, not
compiler defects. Thirteen constant-loop cells used correct conditional
backbranches instead of JRST; the native PDP-6 O2 shift cell used
indexed LSH with a correctly constructed sextet offset. Independent
guest replay of the archived assembly confirmed the loop writes and
canaries and the logical shift results.

The existing gcc_constant_loop_backedge policy now matches a branch
to the same previously defined local label and a subsequent POPJ.
It admits JRST, conditional JUMP/AOJ/SOJ and AOBJ branches; forward
branches, non-branch instructions and comment-only matches do not
satisfy the rule. The historical pdp10-lshr-subreg-plus-1 source keeps
its identity and original function but is registered as semantic in
its four native O2 cells. It checks 256 consecutive and five boundary
indices against independent sextet expectations without prescribing
SUBI or forbidding indexed LSH. The compiler's SUBREG recognition
guard is unchanged.

Qualification: exact Basilisk SIMH replay 14/14; Charybdis SIMH
48/48 across all registered loop profiles and four native shift cells,
plus PDP-6 AAP 1/1. A deliberately incorrect mask in a private copy
produced run_fail with a strict nonzero runner exit. The declared
codegen audit passes (534 directives, 27 asserted arguments); its
inventory now excludes non-codegen directives and accounts for the
two existing GCC string comparison helper-symbol assertions.
Private evidence: Charybdis HOME/tmp/gcc-policy-check.ohBii6wB and
Basilisk HOME/tmp/gcc-policy-repair.IT0oPd2g. The active sweep,
installed toolchain and archived results were not changed.

## Stable parser generation

The C, traditional preprocessor, Objective-C and C++ parser rules use
`gcc/generate-parser.sh` to generate canonical filenames in an isolated
`$TMPDIR` directory before publishing successful output. This avoids
process-specific generated line directives. C and traditional parser
output matched direct canonical Bison 3.8.2 output byte for byte; failed
generation preserved existing output. The legacy Objective-C and C++
grammars retain their pre-existing modern Bison type errors.

## Fresh host reconfiguration (2026-12-28)

GCC master e2bff2149a5a03057302a33d6356ac943da2d3e3 was rebuilt
and installed natively on Kerberos, Phoinix and DevSpace2 (Termux).
Reuse of old build directories failed because of changed settings
or inconsistent Autoconf cache variables. Fresh external BUILD_DIR
configurations resolved these failures without source workarounds.
The superseded default build directories were removed. All three
installed cc1 files match their respective new build artifacts,
and a simple installed GCC -O2 assembly-generation smoke test passes.
Charybdis's active GCC/testkit optimization working trees and retained
sweep evidence were intentionally not replaced. This is native host
installation evidence, not a new full compiler or guest qualification.
Evidence on each rebuilt host: HOME/tmp/gcc-reconfigure.log and
HOME/tmp/gcc-reconfigure.dir.
