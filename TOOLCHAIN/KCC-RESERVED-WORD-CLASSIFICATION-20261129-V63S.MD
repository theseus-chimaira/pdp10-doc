# Native KCC v63s: reserved-word classification in KCPP

Compiler 2924038, parent 7e3e399. DAIMOS-testkit 231becd;
PDP10-testkit 3e290f4c. Roadmap:
KCC-RELOCATION-OPPORTUNITIES-20261129-V63Q.MD.

## Boundary

KCPP derives its reserved-word table from CCTOKS.H, including the
six GNU qualifier aliases. It constructs a compact sorted index
once per translation unit using the historical language-mode
rules. Lookup uses binary search after macro expansion and token
pasting. The integrated compiler retains its original keyword
symbol table; split CORE and KPARSE do not allocate keyword symbols.

KPT9 adds tag 253: one keyword token-code octet, one attribute
classification octet (possibly zero), and original spelling.
The reader validates the token range, reserved-word token class,
attribute hint range, nonempty spelling, and absence of embedded
NUL or quoted-identifier delimiter. It exposes raw T_IDENT and
spelling to PP consumers, but does not intern the keyword.
CCLEX returns the cooked keyword code with csymbol NULL.
Type-name/declaration recognition uses token class directly;
ordinary identifier symbols and typedef lookup remain unchanged.

KPT8 attribute-only records retain their layout (tag 254).
KPT8 and KPT9 are incompatible; install KCPP and KPARSE together.
KIR3 and KPCODED are unchanged. Producer and consumer must use
matching language-mode options. As with the preceding literal
and attribute records, the reader trusts the producer's semantic
classification rather than repeating the spelling lookup.

## Static native DXR image plus BSS (36-bit words)

| Phase | v63r | v63s | Delta |
| --- | ---: | ---: | ---: |
| KCC | 6300 | 6300 | 0 |
| KCPP | 32561 | 33125 | +564 |
| KPARSE | 64596 | 64558 | -38 |
| KGEN | 70450 | 70450 | 0 |
| KOPT | 29257 | 29257 | 0 |
| Total | 203164 | 203690 | +526 |

Native assembly of getsym shows calloc(1,0114), i.e. 76 9-bit
address units or 19 words per SYMBOL, before allocator overhead.
The independent keyword oracle verifies these counts:

| Mode | Symbols avoided | Payload words avoided |
| --- | ---: | ---: |
| GNU99 | 71 | 1349 |
| GNU89 | 71 | 1349 |
| C99 | 35 | 665 |
| C89 | 32 | 608 |

For GNU modes the static reduction plus avoided allocation
payload is 1387 words in KPARSE. This is not a measured peak RAM
reduction. The KCPP table/index cost is already included in its
static size. KPARSE has 978 words of static headroom below 65536,
before load base, kernel reservation, heap and stack. Temporary
parser growth during redistribution is acceptable.

## Validation

- Independent keyword oracle: all four dialects, with original
  spellings, GNU aliases and near misses preserved.
- Five diagnostic cases, eight malformed keyword records and
  two incompatible stream versions.
- 104 valid corpus comparisons: byte-identical KIR, KPCODE
  and assembly; only intended KPT format changes.
- Ten generated PDP-6 programs executed successfully.
- Four pre-existing aligned-typedef fixture rejections identical.
- 120904 keyword records; KPT bytes 17195264 -> 17435364
  (+240100, approximately 1.4 percent).
- Full integrated/split phase gate passed all 80 cases.
- All five native DXRs build and link. Three existing build
  notes remain.

The independent reference test initially had a string-escaping
error and a duplicate-occurrence count in strict C mode (the
preprocessor recovers from backtick spelling). These harness
issues were corrected before acceptance. No compiler regression
was established by them.

Evidence: HOME/tmp/kcc-keywords-v63s.tMxzqz
(native.log, phase.log, test-accepted.log, stage.log, local.tar.gz).
Archive SHA256:
adad93d40838f80c71fbc70bead027549357efffe6ed9c3df0e84e353c731a70.

Staged only; installed bootstrap and DAIMOS sources unchanged.
Actual full native compiler execution, peak process RAM and
compilation-speed impact remain unmeasured.

## Next steps

Investigate moving the context-independent attribute syntax
scanner into KCPP, while retaining declaration attachment,
size conflicts and deferred diagnostic timing in KPARSE.
Do not repeat the rejected string-transport design without
better memory evidence. Move the duplicated loop-entry proof,
label and conditional-expression validation out of KGEN next.
The A-E KGEN-to-KOPT candidates remain in the persistent
relocation roadmap.
