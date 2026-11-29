# Native KCC v64l: finalized pointer arithmetic in KOPT

Compiler e4970bc, parent 081542a. DAIMOS-testkit 84ef86f.

KGEN resolves pointed-to type, native size, packed bit stride,
operand evaluation and physical registers. It emits typed
ASM_PTRADJUST_V64L or ASM_PTRSUB_V64L records. KOPT and the
integrated compiler share the S-field selection and expansion.
Native byte pointers use ADJBP/SUBBP, native word pointers use
word arithmetic and logical S=1 pointers use the packed bit stride.
The subtraction operands must address the same array. The left
register pair is reserved in KGEN, with the result in its first AC.
AC16 is reserved for the representation test. The internal branches
do not involve VREG state, and the previous two temporary operand
stack slots are eliminated. Target-specific pseudo-op expansion
still owns any scratch-register preservation it requires.

KPCODED version 15 rejects version 14 streams and vice versa.
KPT and KIR5 are unchanged. Keep all phase executables matched.

## Static native DXR image plus BSS (36-bit words)

| Phase | v64k | v64l | Delta |
| --- | ---: | ---: | ---: |
| KCC/KCPP | 34922 | 34922 | 0 |
| KPARSE | 60887 | 60887 | 0 |
| KGEN | 69218 | 68745 | -473 |
| KOPT | 29481 | 29829 | +348 |
| Total distinct images | 194508 | 194383 | -125 |

Relative to v64j, KGEN has lost 1085 words. Another 7305 words
must be removed for 60K and 11401 for the preferred 56K target.
KPARSE retains 553 words below 60K. KOPT has 31611 words of
headroom below 60K. Peak heap, stack, total physical RAM and
compiler execution speed are not measured here.

All native phase links and 80 integrated/split compiler comparisons
passed. Actual hosted split phases generated code for 22 successful
PDP-6 guest runs, including the candidate mixed-width stress fixture
in both modes. Eleven malformed records and both mixed-version
directions were rejected. Both relocated operations were present.

The optimized v64k output for the new mixed-width stress fixture
did not finish within three million steps / 35 seconds. The v64l
candidate completed within 10000 steps in the initial reproduction
and passed the final suite in both modes. The precise baseline
nontermination cause has not been isolated. This is not a speed
measurement. A separate GCC-only packed pointer-member fixture
was rejected by the existing KCC packed-member restrictions and
is outside this relocation's supported input corpus.

Evidence HOME/tmp/kcc-ptrarith-v64l.HxgrGC (native-final.log,
phase2.log, test-final.log, stage.log, local.tar.gz).
Final hosted/guest evidence HOME/tmp/kcc-pointer-arith-v64l.oowd6yz8.
Archive SHA256:
107df13a4ef80334a68dbdd0efa52d5ab5be41b05048f0000f29bec0e177a7e5.
Full native compiler execution under DAIMOS remains unverified.

The complete development archive was installed into PDP10_PREFIX
(/home/theseus/cross); all five installed DXRs matched the staged
files and passed dxrcheck. The previous bootstrap was backed up in
HOME/tmp/kcc-bootstrap-before-v64l.SM3vdW/local.tar.gz.
This installation does not signify 60K static compliance.
