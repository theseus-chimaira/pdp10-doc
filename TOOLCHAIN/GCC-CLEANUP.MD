# GCC 3.2 PDP-10 CLEANUP TODO

DATE: 2026-06-19

SCOPE: KEEP THE EXISTING 'GCC-3.2-PDP10' TREE CLEAR, TESTABLE, AND MAINTAINABLE.

PRIMARY RULE: PRESERVE VERIFIED COMPILER BEHAVIOR DURING CLEANUP.

SECONDARY RULE: DO NOT TRY TO MOVE LITERALLY EVERY PDP-10-RELATED LINE INTO 'GCC/CONFIG/PDP10'. SOME COMPILER-WIDE ABSTRACTIONS ARE GENUINELY NEEDED FOR PDP-10'S 9-BIT C BYTES, 36-BIT HARDWARE WORDS, BYTE POINTERS, PACKED FIELDS, AND UNUSUAL FLOATING FORMATS. THE GOAL IS TO MOVE PDP-10 POLICY INTO 'GCC/CONFIG/PDP10' AND LEAVE ONLY SMALL, DOCUMENTED, TARGET-GENERIC HOOK SITES IN THE GCC CORE.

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

### Preparation for GCC 4.7

The proposed upstream port baseline is GCC 4.7.4, commit
4d1f511d7f2f312d25d8a343e5d23976fba5d03e, already available in the
local upstream GCC mirror. The current backend identifies its original
compiler as 3.2 20020416 (experimental); a final GCC 3.2 release is not
an exact historical baseline. The consolidation branch remains the
working GCC 3.2 implementation and the behavioral reference, not a
partially upgraded compiler.

The upstream 4.7.4 source accepts pdp10-dec-none in config.sub but
does not contain a PDP-10 target in gcc/config.gcc. The following
interfaces were identified directly in its source:

| Responsibility | GCC 4.7 interface |
| --- | --- |
| Target options | target .opt files |
| Modes and physical sizes | target -modes.def and genmodes.c |
| Floating representation | struct real_format, encode/decode, RESET_FLOAT_FORMAT |
| Valid and normalized addresses | TARGET_LEGITIMATE_ADDRESS_P, TARGET_LEGITIMIZE_ADDRESS |
| Pointer/address spaces | TARGET_ADDR_SPACE_POINTER_MODE, ADDRESS_MODE, CONVERT and related hooks |
| Calls and return values | TARGET_FUNCTION_ARG, FUNCTION_ARG_ADVANCE, FUNCTION_VALUE, RETURN_IN_MEMORY |
| Builtins | TARGET_INIT_BUILTINS, TARGET_EXPAND_BUILTIN |
| Output | TARGET_ASM_INTEGER, TARGET_PRINT_OPERAND, TARGET_PRINT_OPERAND_ADDRESS |
| Optimization cost | TARGET_RTX_COSTS, TARGET_ADDRESS_COST |

The existing PDP-11 backend illustrates separated constraints,
predicates, options, mode definitions and target-owned floating
encode/decode functions. Its data formats are not a PDP-10 substitute.

Preserve BITS_PER_UNIT=9, BITS_PER_WORD=36, UNITS_PER_WORD=4 and the
word-addressed REAL_UNITS_PER_WORD=1 semantics of the current port.
Preserve the 36-bit pointer representation, typed native and packed
byte pointers, local and extended addressing, exact-width fields,
71-bit integer arithmetic in 72-bit storage and the raw72 ABI.
Named address-space hooks are candidates, not a proven replacement
for pointee-type-dependent pointer encodings. Preserve the DEC
36/72-bit floating representation, including native Type 166
rounding and boundary behavior. A newer optimization pipeline must
not silently assume IEEE semantics or byte-addressed hardware.
Use existing target interfaces before proposing new generic hooks.
Do not transplant GCC 3.2 generic patches wholesale.

The physical-word RTL interface in pdp10-protos.h now provides the
three shared operations used by both expr.c and the backend:
pdp10_gen_word36_constant, pdp10_plus_constant_word36 and
pdp10_decompose_symbolic_word36. The word container is shared;
the actual CONST_INT/CONST_DOUBLE encoding remains backend-owned.
Four duplicate helper implementations were removed from expr.c.
This isolates one representation-dependent boundary for the port.

The DI/DF move consolidation retains distinct machine constraints
and instruction lengths while sharing DF output templates between
CPU classes. genrecog accepts SCRATCH in CLOBBER without treating it
as a valid ordinary SET destination. Generated recognizer source
is byte-identical across this diagnostic correction.

The efd444a0 consolidation state passes native build, isolated
installation and 81 exact target file comparisons on Charybdis,
Basilisk and Android; all 58 installed archive/assembly hashes
agree across those hosts. The move matrix passes 684 cells on
Charybdis. The subsequent physical-word interface change passes
81 target file comparisons, 400 address matrix cells and four
extended symbolic object/link tests on Charybdis. Optional KLH10
guest execution remains unqualified. The later interface change
still requires the native builds on Basilisk and Android. Kerberos
is excluded from further GCC qualification; production is unchanged.

GCC 4.7 requires GMP, MPFR and MPC at host build time. The native
Charybdis header probe failed at mpfr.h; check and provision the
development dependencies before starting the new compiler build.
No GCC 4.7 target compiler has been built yet.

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
