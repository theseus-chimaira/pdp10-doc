## 2026-11-03 V1058: HISTORICAL SOURCE STAGING CONSOLIDATION

THE OLDER `PUSH/KCC-NATIVE-SOURCE-20261008-V1` DAIMOS BRANCH USED
A FIVE-ARGUMENT CONVERTER AND INSTALLED A PLACEHOLDER NATIVE MAKEFILE.
CURRENT MAIN'S SIX-ARGUMENT STAGER ALSO INSTALLS ABI HEADERS, BOOTSTRAP
OBJECTS AND THE DAIMOS.MK PLATFORM DESCRIPTION. THE OLD SOURCE AND
ITS UNRELATED HISTORICAL VM/STORAGE COMMITS ARE RETAINED IN DAIMOS
MAIN ANCESTRY, BUT WERE NOT REPLAYED. THE OBSOLETE LOCAL/REMOTE
BRANCH NAME HAS BEEN RETIRED.

THIS IS A SOURCE-PACKAGING RECONCILIATION, NOT NATIVE KCC SELF-HOSTING
ACCEPTANCE. NO 32K TESTS OR KCORE OPTIMIZATIONS WERE PERFORMED.

# NATIVE KCC SOURCE PACKAGE

THE DAIMOS PDP-6 BOOT-IMAGE BUILD INSTALLS THE CURRENT KCC COMPILER SOURCE
TREE UNDER /OPTION/SOURCE/KCC. THE DIRECTORY INCLUDES THE ROOT C AND HEADER
FILES, THE ROOT ASSEMBLER SOURCE, RUNTIME C/ASSEMBLER SOURCES, SELF INCLUDE
HEADERS, DAIMOS ABI HEADERS, AND BOOTSTRAP OBJECTS/ARCHIVE. THE TWO NATIVE
BUILD FILES ARE MAKEFILE AND DAIMOS.MK.

THE SOURCE DIRECTORY IS DISTINCT FROM THE EXECUTABLE INSTALLATION AT
/OPTION/BASE/EXEC/KCC AND /OPTION/BASE/LIBEXEC/KCC.

## FORMATS

C AND HEADER FILES USE C-SIX ENCODING, WHICH PRESERVES THE CASE-SENSITIVE C
TOKEN REPERTOIRE ON SIXBIT RECORD FILES. HISTORICAL FORM-FEED PAGE SEPARATORS
ARE REPLACED WITH SPACES. ASSEMBLER SOURCES ARE UPPERCASED, TABS EXPANDED,
AND PACKED AS S6REC FOR NATIVE DAS. MAKEFILE IS UPPERCASE S6REC WITH A
DAIMOS PLATFORM SELECTOR. DAIMOS.MK IS UPPERCASE S6REC WITH NATIVE '>'
RECIPE MARKERS.

## GENERATED NATIVE FILENAMES

D6FS limits each component to 24 SIXBIT characters, independently of
DSH's token length. The native generated chain variants use the stems
CHAIN-PARSE and CHAIN-GEN, with .S and .DOBJ suffixes. Both derive from
RUNTIME/DAIMOS-CHAIN.C using KCC_CHAIN_PARSE or KCC_CHAIN_GEN.
BOOT-PARSE, BOOT-BACKEND and BOOT-GEN derive from
RUNTIME/DAIMOS-BOOTSTRAP.C with the matching KCC_BOOT_* phase selectors.
Hosted build stems use daimos-chain- and daimos-bootstrap- prefixes.
Development revision identifiers are not part of these names. The source stager checks explicit BUILD components and
implicit .S-to-.DOBJ names before converting sources. Boundary tests
accept a 24-character object name and reject 25-character names,
including a dependency on a continuation line. The complete native
output inventory fits the limit. No filesystem layout or ABI change.

## NATIVE COMMANDS

FROM DSH, THE USER CAN RUN:

    MAKE -C /OPTION/SOURCE/KCC NATIVE
    MAKE -C /OPTION/SOURCE/KCC BUILD/KCPP.DXR

THE CURRENT DAIMOS.MK DECLARES SOURCE, OBJECT, ARCHIVE, AND LINK RULES FOR
KCPP, KPARSE, KGEN, KOPT, AND THE KCC DRIVER. IT USES INSTALLED BOOT OBJECTS
AND THE NATIVE LIBC ARCHIVE. THESE ARE INTENDED NATIVE BUILD COMMANDS, NOT
PROOF THAT ALL PHASES COMPILE, LINK, OR PASS SELF-HOSTING TESTS ON TARGET.

## HOST PACKAGING VALIDATION

THE HOST BOOT-IMAGE BUILD CONVERTS SELECTED SOURCES AND INSTALLS THEM IN
D6FS UNDER /OPTION/SOURCE/KCC. D6FS IMAGE VALIDATION IS NOT EQUIVALENT TO
EXECUTING KCC, MAKE, DAS, OR DLINK INSIDE THE PDP-6 SIMULATOR. NO NEW
NATIVE ACCEPTANCE RESULT IS CLAIMED IN THIS DOCUMENT UPDATE.

## C-SIX AND C TRANSLATION PHASES (V66P, 2026-12-01)

C-SIX IS A STORAGE TRANSCODE, NOT A C PREPROCESSOR. ALL TRIGRAPH
CHARACTERS ARE DIRECTLY REPRESENTABLE; THE CONVERTER PRESERVES THEIR
ORIGINAL SPELLING. THE DECODER RECONSTRUCTS PHYSICAL LF AT S6REC RECORD
ENDS. KCPP THEN REPLACES TRIGRAPHS IN PHASE 1 AND REMOVES BACKSLASH-LF
PAIRS IN PHASE 2, INCLUDING TRIGRAPH BACKSLASHES ACROSS RECORDS. TOKEN
REPLAY DOES NOT REAPPLY EITHER PHASE. NO C-SIX FORMAT CHANGE.
HOSTED KCPP TOKEN STREAMS AND INTEGRATED ASSEMBLY ARE BYTE-IDENTICAL
FOR ASCII, PACKED ASCII7 AND C-SIX FIXTURES; ACTUAL CSIX CONVERTER
ROUNDTRIPS AND MIXED-FORMAT INCLUDES PASS. SEE THE V66P SECTION OF
KCC-FREESTANDING-C99-20261201-V1.MD. NATIVE GUEST EXECUTION IS NOT
ESTABLISHED BY THESE HOST CONTAINER TESTS.

## V66S UNIVERSAL CHARACTER NAME LITERALS (2026-12-01)

UCN ESCAPE SPELLING IS ASCII AND TRANSCODES LOSSLESSLY IN C-SIX.
SOURCE DECODING IS INDEPENDENT OF EXECUTION BYTE WIDTH. NARROW UCN
LITERALS MAP REPRESENTABLE SCALARS DIRECTLY TO THE SELECTED 7/9-BIT
BYTE, OTHERWISE TO '?'; WIDE LITERALS RETAIN THE SCALAR. IDENTICAL
KPT AND ASSEMBLY VERIFIED ACROSS ASCII, PACKED ASCII7 AND C-SIX.
NO NEW CHARACTER WIDTH OR STORAGE FORMAT. UCN IDENTIFIERS STILL OPEN.

### v66t UCN identifier transport

UCN source spellings are ASCII and survive the existing C-SIX conversion
without changing its format. The preprocessor preserves token spelling;
canonical identifier keys are used for symbol identity, with sparse
long-internal-name storage and reversible external assembler keys.
KIRL/KIRM 13/14 and KPCODED29 transport the new representation. Older
ASCII streams remain readable; incompatible downgraded UCN streams are
rejected. Use a matching set of compiler phases. Hosted split-phase and
C-SIX source checks pass; native guest execution has not been demonstrated.

### v66u: allocation and stream changes

KPCODED30 carries switch records up to 2051 words for 1023 cases;
compatible older streams retain their 2048-word bound. Use matching
compiler phases. Literal arenas and include frames allocate dynamically;
committed string references remain valid until declaration reset.
Quoted includes use the physical including file, not its logical
#line name. C-SIX source representation and nine-bit ABI unchanged.
Hosted phase identity passes; native execution and peak memory are
not yet established.

### Hosted ILP32 source and UCN portability (2026-12-23)

KCC 245a34f preserves complete 36-bit source words and the C99 Annex D
initial-digit range flag at numeric bit 32 on 32-bit hosts. The native
PDP-10 source word and UCN table remain single-word values; host source
words use a type at least 64 bits wide. Record lengths and file word
counts are unchanged. Literal execution mapping is emitted only in
literal consumers; the identifier reader does not emit that unused
helper. No C-SIX, ASCII7 container, token or target ABI changes.

The full hosted build and installation on x86-64 Charybdis and ARMv7
Alpine report zero compiler warnings. Both pass the existing token and
assembly comparisons for ASCII, packed ASCII7 and C-SIX, converter
roundtrips, mixed-format includes and malformed trailing escapes.
The extended regression (pdp10-testkit f81b81db) rejects all 28 first/last
scalars of the fourteen initial-digit ranges and accepts them in
noninitial positions. Before the fix, ARM accepted U+0660 initially.
Native-target compilation of ccsrc, ccsym, ccpp and cclex is warning-free;
this is not full native KCC guest self-hosting qualification.
