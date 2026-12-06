# DAS V11 stack lifetime reduction

2026-12-06. Native SIMH/D6FS, V10 reference. User requests
investigation of 768-word per-image stack, around 640 to 704
actual high-water acceptable with validated headroom.

## Implementation and measurements

add_lit_text shares the existing 65-word packed record buffer
only after canonicalization and the complete lookup scan.
Synchronous append finishes before literal_image_words or
another parser call. Output queue remains separate. Literal
canonicalization reuses a token name as replacement text after
lookup, and SET snapshot result overwrites the consumed input
symbol. set_snapshot_lookup's 18-bit bounded generation needs
at most six decimal digits plus seven-character prefix and NUL;
16-character native buffer. Host/legacy code paths retained.
KCC frame allocations (excluding caller/return bookkeeping)
add_lit_text 132 -> 68, literal_canonicalize 95 -> 57,
set_snapshot_lookup 17 -> 5 words. V11 overlay TEXT layout
9997, prepare 1905, emit 10359, finish 8542, cold 9981,
setup 1134. Window 10368 (-32), tail 272; bundle 41946.
Image 2483 + BSS 11094 + stack 1024 + origin 16 = 14617.
Rounded user VM 15360 + U-area 328 = direct peak 15688.
No physical allocation reduction yet; another 281 logical
words required with current stack. Hypothetical 768 reservation
would leave 14361, only 25 above 14336 VM boundary.

## Qualification

Observed SIMH/D6FS stress 63/63 (26 process exits, max stack
643), installed regression 21/21 (10 exits, max 772).
All 36 exits peak 15688, bad=0. SETMIX and SETTEXT each
673 words, but FORWARD DOBJ still 772. The preliminary
673 maximum covered only part of the regression, not the
complete workload set. Parallel output and combined maximum
expansion depth pass. Final native pair exactly matches tested
candidate; host DAS binary SHA256 unchanged
5b374c140a4173684d798d829660fc451bc18625a33f6a6a26a15197b9e913ac.
No claim of a proven 768 stack bound.

## New expression correctness blocker

Separate source fixture tests (all within existing line limit):
V11 4/18 probes pass (four parentheses and sixteen unary
minus signs); 14/18 fail for eight or more parentheses or
64/200 unary signs. V10 unmodified reference at eight
parentheses also fails: read-only SIMH observer reports SP
15380, outside VM 15360, bad=1. This is inherited recursion
overflow, not caused by V11's buffer reuse. Do not reduce
supported source limits or hide the failing evidence.
No global change to EXEC's 1024-word stack reservation.
Per-image sizing requires compatible admission, startup and
swap semantics; no ABI/KCORE change made.

V12 isolated expression prototype replaces recursion with
variable-size explicit pending frames: one word per group,
two words per binary op (full value plus packed provenance),
unary chains composed as affine transforms. First build
fails protected-tail gate: layout 10426 vs allowed 10096,
emit 10788. Experimental window 10800 fits same hard 15360
user extent (logical 15049), no physical increase. Prototype
not accepted as V11 production; correctness and size still
need qualification. KCC generated VLA assembly in standalone
probe; target parser tests needed before claiming support.

Stable clean DAIMOS plus prior packaging; current GCC/DSH
work not qualified. No TSFS/DTFS tests, shared prefix install
or commit.

## Evidence

/home/theseus/tmp/das-stack-20261206-v1.tuIWyp
stress-v1, regression-v1: guest-v1/run/results.tsv and simh.log
expression-v10, expression-v11: retained failure evidence
build-v3.log: V12 initial size gate rejection
build-v4: isolated V12 larger window
final-build-v11.log and final-native-v11: exact published pair
Testkit tests/validation/das-stack-20261206-v1.
SHA256:
das.c: 0b3ea6ee14a8680d46f99473a12cd4764e6fa272c0d69fc7aee655022aa68414
Makefile: 072d443afcb97126f9d7bb2062bd4513b1441b55aa97f150ee645d3901391560
das.dxr: 19974b509c6949109cac6ac587c6b29de2f73f9b9825a74710a42437e3d1dcd6
DOVL02: 31e75529a307ddc24e3447ce3b17bf193b9e4b9241665da15e7fc16001b456b8
