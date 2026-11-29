# Native KCC v63r: GNU attribute classification in KCPP

Compiler 7e3e399, parent c0ed08c. DAIMOS-testkit ab345cb;
PDP10-testkit a65cfc6b. Persistent relocation roadmap:
KCC-RELOCATION-OPPORTUNITIES-20261129-V63Q.MD.

## Boundary

KCPP classifies the 28 recognized GNU attribute names and their
double-underscore aliases with a sorted table and binary search.
The integrated compiler shares the classifier. KPT8 adds tag 254
for a classified identifier: one classification octet followed by
its original spelling. All other token payloads remain unchanged.
The reader validates nonempty spelling, classification range and
absence of embedded NUL or a leading quoted-identifier delimiter;
it exposes T_IDENT and a separate classification hint. Pushback
preserves the hint until the next actual token read.

The hint is context-independent. Only the parser's GNU attribute
scanner consumes it. Ordinary identifiers, macros, ignored
attribute arguments, language keyword processing, attribute
placement, diagnostics, type attachment and width conflicts remain
parser-owned. Unknown names retain their original unclassified
T_IDENT records. No extra per-token allocation or identifier table
is required in KPARSE. KCPP performs classification for identifiers
outside attributes too; the compilation-speed impact is not yet
measured. The hint is trusted as producer classification, just as
the decoded literal payload is trusted. The reader does not link
the spelling table to revalidate its semantic meaning.

KPT7 and KPT8 are incompatible; install KCPP and KPARSE together.
KIR3 and KPCODED are unchanged.

## Native static DXR image plus BSS (36-bit words)

| Phase | v63q | v63r | Delta |
| --- | ---: | ---: | ---: |
| KCC | 6300 | 6300 | 0 |
| KCPP | 32220 | 32561 | +341 |
| KPARSE | 64890 | 64596 | -294 |
| KGEN | 70450 | 70450 | 0 |
| KOPT | 29257 | 29257 | 0 |
| Total | 203117 | 203164 | +47 |

KPARSE has 940 words of static headroom below 65536; KCPP has
32975. KGEN remains 4914 words above 65536. Load base, kernel,
heap and stack excluded. Temporary parser growth is acceptable
during redistribution; 64K is not a hard intermediate development
limit.

## Validation

- 56 recognized spellings and seven near misses checked independently.
- Eight diagnostic cases, six malformed hints and two incompatible
  versions checked.
- 100 valid differential corpus pairs: identical KIR, KPCODE and
  assembly, with token records differing only by expected hints
  and version. Eight generated PDP-6 program executions passed.
- Four identical baseline rejections of the GCC-oriented aligned
  typedef fixture, both modes and input targets. No new rejection.
- 2532 classified records across the corpus: KPT bytes 16532756
  -> 16535288 (one extra octet per classified identifier).
- Integrated/split phase gate passed all 80 cases.
- All five native DXRs build and link. Three existing build notes
  remain. Complete native compiler execution, peak process RAM,
  and compilation speed are not established.

Evidence: HOME/tmp/kcc-attr-v63r.MMUTNi (native.log, phase.log,
test-final.log, stage.log, local.tar.gz).
Archive SHA256:
1d6d3fd0c869ec70c940c706fe34e97c9716e854af73d65c649656dfa61159c9.
Staged only; installed bootstrap and DAIMOS kernel unchanged.

## Next KPARSE to KCPP opportunities

The baseline v63q CCLEX native function spans were verified by
temporary aliases with byte-identical assembled text/data:
skipgnuattr 457, gnuattrname 113 (partly addressed by v63r);
skipcxxattr 38; trident 130; spcident 106; cchar 490;
trstrcon 240; trchrcon 117; slcencode 30; slcpromote 96.
These are gross sizes, not expected savings. The CCSYM alias
survey did not reproduce the original object; no function-span
size is quoted for syminit.

Investigate reserved-word classification next, including removal
of eagerly allocated keyword symbols from KPARSE. Current SC_RW
and csymbol contracts must be audited before doing so; raw tokens
within attributes and quoted identifiers remain spelling-sensitive.
An opcode hint alone will not remove keyword allocation unless
the corresponding symbol ownership is changed. Full attribute
syntax scanning is another candidate, but preserve parser
placement, conflict and diagnostic timing. The remaining character
and string decoder is substantial; do not repeat rejected v63m
transport experiments without a better representation.

Then move duplicated KGEN loop-entry, label and conditional
analysis, followed by larger induction annotations as appropriate.
KGEN-to-KOPT A-E remain recorded in the roadmap.
