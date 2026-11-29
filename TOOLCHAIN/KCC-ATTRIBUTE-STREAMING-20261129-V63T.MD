# Native KCC v63t: streaming GNU attribute syntax

Compiler 9e0c37d, parent 2924038. DAIMOS-testkit 12000fc;
PDP10-testkit 52a40eb7. Roadmap:
KCC-RELOCATION-OPPORTUNITIES-20261129-V63Q.MD.

## Boundary and correctness

KCPP scans GNU attribute syntax after macro expansion, retaining
depth and argument state without a token buffer. It emits ordered
events at their original source locations. KPARSE owns declaration
attachment, pending width conflicts and diagnostic emission.
Ignored C++ attribute contents remain protected from GNU scanning;
the existing C++ attribute scanner remains in KPARSE. A barrier
preserves the lexer boundary around adjacent string literals.

KPTA adds event tag 252 and deferred integer diagnostic tag 251.
Events carry their operation and, as applicable, alignment, width,
or original diagnostic spelling. The reader validates lengths,
ranges and names. Keyword tag 253 now carries only the token
code; attribute-name tag 254 is no longer needed. Integer
records omit the obsolete alignment-prefix octet; narrow
descriptors are seven octets, wide twelve, plus spelling if
required for diagnostics. Floating records are unchanged.
KPT9 and KPTA are incompatible. KIR3 and KPCODED are unchanged.

The old scanner interned identifiers in attributes and counted
them as C references to existing symbols. For example, an
otherwise unused tentative static named unused was emitted when
an ignored unused attribute appeared. The integrated scanner now
uses macro-only raw identifier lookup in attribute arguments;
KCPP uses the same lookup within the streaming scanner. Both
preserve macro expansion without ordinary C-symbol allocation.
The focused regression confirms the old emission and the new
unused-object diagnostic and omission in both optimization modes.
The integrated candidate also omits the object.

## Static native DXR image plus BSS (36-bit words)

| Phase | v63s | v63t | Delta |
| --- | ---: | ---: | ---: |
| KCC | 6300 | 6300 | 0 |
| KCPP | 33125 | 33673 | +548 |
| KPARSE | 64558 | 64519 | -39 |
| KGEN | 70450 | 70450 | 0 |
| KOPT | 29257 | 29257 | 0 |
| Total | 203690 | 204199 | +509 |

The initial scanner increased parser static size. Removing obsolete
identifier hints, keyword spellings and integer alignment fields
made the final relocation smaller in KPARSE. The aggregate increase
is accepted for redistribution, correctness and lower symbol/stream
storage. The corpus removes 136 unused global symbol records over
108 compilation pairs; this is not a per-module or peak RAM
measurement. KPARSE has 1017 words of static headroom below 65536,
before load base, kernel reservation, heap and stack.

## Validation

- 108 valid differential corpus pairs: identical final assembly.
  Graphs differ only in omitted attribute-only global symbols
  and bounded reference count reductions associated with removed
  identifier spellings. 88 KPCODE streams are byte-identical.
- 19 diagnostic comparisons, event encoding oracle, eight malformed
  event records and two incompatible version rejections.
- 12 focused PDP-6 program executions and two additional executions
  of the unused-static regression, all passed.
- Four pre-existing aligned-typedef fixture rejections identical.
- 292 attribute events; KPT bytes 17498042 -> 16787474
  (-710568, approximately 4.06 percent).
- Final integrated/split phase gate passed all 80 cases.
- All five native DXRs build and link. Three existing build notes
  remain. KI10 cases select input preprocessing/parsing target;
  compact generation remains PDP-6.

Evidence: HOME/tmp/kcc-attrscan-v63t.CqQdZS
(native-raw.log, test-raw.log, unused-final.log, phase-raw.log,
stage.log, local.tar.gz). Archive SHA256:
ecd77158e00380be273d47133f4c9e814dbdf39f31215780aaf906f6d8dc90c0.
The archive is staged only. Installed bootstrap and DAIMOS
kernel remain unchanged. Actual peak process RAM, full native
compiler execution and compile speed remain unmeasured.

## Next steps

Move duplicated loop-entry proof (istrue, value, lookup: 374
gross words) from KGEN to KPARSE using a typed-tree annotation.
Then label/termination and conditional-expression validation,
followed by induction recognition. Temporary parser growth is
acceptable as previously agreed. A-E KGEN-to-KOPT candidates
remain in the persistent roadmap. Do not repeat rejected
string-transport experiments without better memory evidence.
