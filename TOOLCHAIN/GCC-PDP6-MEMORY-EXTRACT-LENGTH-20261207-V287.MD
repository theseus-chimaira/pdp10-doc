# PDP-6 GCC memory extraction length v287

Pattern 30 shares selection between the memory-shift printer and its
length query. The original large-model direct extraction predicate no
longer depends on the length attribute. Shared unsigned extraction
template selection, indirect bitfield predicate and static fragment
geometry preserve the emitted code. The query performs no output,
operand rewriting or statistics updates. Direct fragments occupy one
word, fallback sequences two or three, indirect reconstruction three
or four, and crossing static packed fragments four.

Four base/native PDP-6 ABI71/72 profiles, 568 recognized strict cases
per compiler (248 one-word, 248 two-word, 40 three-word, 32 four-word).
All sequences exact, v287 lengths exact, 16 rejected forms unchanged.
Repeated length queries preserve recog operands and emit no text.
The first two synthetic attempts failed due to missing detached RTL
chain initialization and an incorrect assumption about C field
alignment. The corrected probe uses real 36-bit bitfield metadata,
explicit memory attributes and symbolic byte pointers; logs retained.
All 68 natural configurations, 136 fresh AAP/SIMH outcomes pass, all
objects identical; aggregate text 53505 words. All 12492 current
printer calls in the 24 trace cells have exact final lengths. The 84
redundant extension calls removed in v284 stay absent. The original
1078 v279 length observations are resolved in this measured domain,
not a universal source-coverage claim.

Two manual testkit tests registered. The pre-existing script ownership
audit has 36 issues. No global producer/cost rebind, install or commit.
Private work HOME/tmp/gcc-pdp6-memory-extract-length-v287.E0M34GSi.
Manifest PDP6-GCC-MEMORY-EXTRACT-LENGTH-20261207-V287.json.
SHA256 c22aa9014643ae2fa24df41b531de5abd300f02cab6b1ae4819f2b4c23108e64.
G2/G5-G7 remain open; v261 last integrated.
