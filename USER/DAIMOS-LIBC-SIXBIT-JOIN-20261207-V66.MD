# DAIMOS libc SIXBIT join and DSH integration (V66)

The generic SIXBIT join is now in the DAIMOS hosted libc source
tree. DSH V66 is a private linked candidate based on V64; V54
remains the accepted production shell. User direction: keep DSH
in C where possible; use native assembly for reusable architecture
primitives rather than moving DSH-specific policy to assembly.

## Interface

    unsigned int u_s6_join(kword_t *dst, const kword_t *left,
        unsigned int left_len, unsigned int separator,
        const kword_t *right, unsigned int right_len);

Declared in userland/libc/u.h. Inputs are raw packed SIXBIT
payloads, not counted records. Lengths are characters, separator
is a SIXBIT digit 0..63, not ASCII. Canonical zero padding is
required in each partial input word. Empty input pointers may
be null. The caller provides a disjoint destination with
ceil((left_len+1+right_len)/6) words, total length <= 0777777
characters. Return the number of payload words written, with
zero-padded tail. No count header is written. This low-level
primitive does not validate caller lengths or capacity.

Native userland/libc/s6_join-v1.s copies whole left words,
inserts the separator into a pending word, and shifts right
words through the remaining bits. Partial right tail is written
only when necessary. Four preserved ACs are saved. Native
canonical ABI: first four arguments AC1..4; right pointer at
-1(SP), right length at -2(SP). Both GCC and KCC use this ABI.
Following user direction in V67, there is no portable duplicate
implementation. The native libc Makefile builds the assembly
member; the testkit derives expected digits directly from the
fixture inputs.
The object has TEXT59, DATA0, BSS0. A separate archive member
allows unused callers to avoid any RAM cost.

## DSH use

The V66 C wrapper retains metadata decoding, length checks,
192-word RUN limit, count-only operation, and record length
header. It calls u_s6_join only after validating output extent.
No assembly access to DSH variable descriptors or RUN ABI.
The ordinary counted/path append routines also remain C.
The private minimal and standard links extract u_s6_join from
the freshly built actual libc.a, not from a DSH assembly object.
Production V54 dsh_exec.c is deliberately unchanged, to retain
the accepted baseline and experimental reproduction source.

Matched GCC v260, DAS and fresh V54 controls (byte-identical).

| Measure | V64 | V65 env-only | V65 combined | V66 |
|---|---:|---:|---:|---:|
| Minimal initial words | 11706 | 11581 | 11534 | 11635 |
| Standard-111 initial words | 13307 | 13182 | 13135 | 13236 |
| Executor TEXT | 5560 | - | 5284 | 5430 |

V66 saves 130 executor words and includes the new 59-word libc
member: net 71 initial words in both profiles relative to V64.
V66 is 54 words larger than V65 env-only, 101 larger than the
fully native V65 combined build. This is the explicit C-oriented
tradeoff, not a new improvement over V65. Relative to accepted
V54 minimal12025, the candidate saves390; deficit1395 to10240.
Minimal image020256 BSS004265, standard image027264 BSS000360;
origin+stack02020 octal. Both overlay manifests verify. Initial
rounded minimal extent12288 unchanged.

## Qualification

The original V66 native differential passed using a C reference.
V67 removes that reference from libc and replaces it with direct
expected-digit checks in the testkit. GCC and KCC each pass 4624
full SIMH cases and 595 curated AAP cases. All 4225 length pairs
0..64, all 64 separator digits across six alignments, longer
130..144-character left and 144-character right inputs, empty
null sources, zero padding and whole-buffer guards are covered.
The AAP subset covers lengths0..13 plus the same separator
and longer-input cases. An unrelated two-word program linked
with the actual libc archive has a byte-identical image and no
u_s6_join symbol compared with linking without the archive.
The V67 archive is byte-identical to the V66 archive:
31c90277da16540c6b559f78c93dbc4986f87f2991c95ff0009c26a3cb66c5e4.
No changed executable code requires another DSH guest matrix.

Native V66 RUN differential against actual V64 C builders:
4225 name/value pairs times three modes (count-only, exact end,
overflow), corrupt metadata, seven complete RUN block cases
at every applicable capacity. Whole buffers, return values
and used counts match on SIMH. No additional compiler defect
established.

| Guest suite (GCC-built shell) | Probes |
|---|---:|
| Minimal KCC kernel | 120/120 |
| Minimal GCC kernel | 120/120 |
| Standard-111 GCC kernel | 139/139 |
| Total | 379/379 |

All three private D6FS disks CLEAN and orderly HALT. PS reports
minimal13312, standard14336 words. These are momentary values,
not measured process high-water. No new full-pressure/DTFS/TSFS,
instrumented wide/nested, actual-terminal FG, separate malformed
worker or native KCC shell tests in this slice. Existing root
fail-stop, READ regular file defect and worker compatibility
gates remain open. No installation, kernel/production shell
change or commit. V66 supersedes V65 as the C-oriented
experimental development basis; V54 remains accepted.

## Evidence

    HOME/tmp/libc-s6-join-v66.rZrXve
    HOME/tmp/libc-s6-join-tests-v66.oa20D4
    HOME/tmp/dsh-run-native-v66.7yGIYu
    HOME/tmp/dsh-libc-join-link-v66.PBJLXU
    HOME/tmp/dsh-libc-join-standard-v66.SXTaQk

    edcore-dsh-live-v4-kcc-off.XePHEz
    edcore-dsh-live-v4-gcc-off.UkWRrV
    edcore-dsh-live-v4-gcc-on.cto4OF

    minimal DXR d3191b4133a14b080eaf27cf4eb1724fd58fd73dc04b87f926752ec2ad885f0e
    DSHOVL02    c031e11d0be2e8053ecbabc010cf0fb58595743adea4a787f4d65871769b1976
    standard    d17a511673ebd6d5d87428889ac4f5a6b270668ffe453136bdbd7303a4de1273

Testkit tests/validation/daimos-libc-s6-join-20261207-v67.c
and .sh (supersede the V66 reference-dependent fixture); tests/experiments/daimos-dsh-libc-join-20261207-v66.py,
daimos-dsh-libc-join-link-20261207-v66.sh,
daimos-dsh-libc-join-standard-20261207-v66.sh,
daimos-dsh-run-native-20261207-v66.c and .sh.
V67 cleanup/test evidence:
    HOME/tmp/libc-s6-history-v67.hyJDu5
    HOME/tmp/libc-s6-join-tests-v67.ESB9nY

## Historical comparison (V67)

Local historical source checkouts in
HOME/git/pdp10-assembler-reference-20261206-v1:

- ITS f036013, src/alan/balanc.179:1431-1441: SIXSUF
  appends a left-justified SIXBIT suffix within one word.
  It saves T, shifts T left and TT right by six bits until
  T becomes zero, restores T, ORs in TT and returns.
  Used at line397 to generate backup names. The suffix is
  truncated and trailing zero digits do not contribute to
  the inferred prefix length; not suitable for explicit
  length multiword data as-is.
- TENEX 07760e1, cusps/brtp.mac:1626-1694: BASIC CCT.
  concatenates two strings, checks matching byte widths,
  handles null strings, and allocates an appropriately sized
  string via SALOC. or BSLOC. STCPY. at 1226-1243 copies
  complete words and then remaining bytes. CCT. appends the
  second string using ILDB/IDPB. BSLOC. at1387 supports a
  caller-provided byte size, including six bits.
- TENEX deccusps/10s.mac:279-354: FLECS CATSTR/CATSUB
  share CON for copying a counted 7-bit substring to a
  destination byte pointer. This is a runtime library,
  not a SIXBIT monitor primitive.
- ITS doc/sysdoc/_calls.127:3786 onward: SOPEN may accept a
  vector of ASCIZ string pointers, logically concatenated for
  filename parsing. This avoids needing a materialized
  concatenation for that particular consumer, but is not
  the packed output operation required by RUN.

Targeted text search found no exact length-aware multiword
SIXBIT join with a separator in the examined ITS, ITS-138,
TENEX and WAITS trees. TOPS-10/TOPS-20AN local checkouts do
not contain unpacked assembly source files; no claim about
their entire historical tape contents is made. The found
routines demonstrate established packed word/byte-copy
techniques, not a drop-in replacement. No algorithm or ABI
change to u_s6_join was made in V67.

Active work: DAIMOS TODO_USERSPACE.MD.
