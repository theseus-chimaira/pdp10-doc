# GCC v60s: native aggregate subobject copies

GCC `0a07627e`; testkit `c5b0391a`; parent GCC v60r.

A complete word-aligned BLKmode aggregate has no scalar mode bit size.
get_inner_reference incorrectly replaced BLKmode by VOIDmode, causing
an aligned two-word record to be extracted as a 71-bit arithmetic
pair, with shifts/repacking that corrupt the independent physical
bits. Retain BLKmode for positive whole-word sizes and constant
whole-word offsets. Ordinary unaligned slice extraction is unchanged.
The original nested_struct_byte_copy_deep_more.c then passes 44/44.
On PDP-6 O0 the frame decreases from 023 to 021 octal words, and the
nested assignment uses a direct BLT rather than arithmetic repacking
and a two-word temporary.

A second independent probe exposed a pre-existing address-unit guess:
BLT expansion, output and two peepholes divided symbolic or indexed
word offsets by four when their magnitudes were multiples of the copy
length. A legitimate src+010 became src+2 for a two-word block. Remove
these guesses and their helpers. Retain removal of the architectural
selector from symbolic constant word addresses; native offsets already
express physical word displacements. The earlier array-copy fixtures
which motivated the guesses still pass without them. No additional
runtime, register reservation or writable data. Four compiler files
change by +21/-296 lines. This is not a claim about all BLKmode
producers or extended-section execution.

Independent gcc-native-block-subobject-v60s.c checks two-word mixed
byte/short records at offsets 8 and 10 (decimal), direct and indirect
copies, globals and stack, adjacent sentinels, signed and high-bit
fields. Old compiler 0/44, BLKmode-only experiment 8/44, accepted
candidate 44/44. Original nested copy, new oracle, gcc_struct_local_copy_min
and struct_array_call: 176/176. The initial incomplete experiment's
superseded guard replay was terminated; only the full final comparison
is acceptance evidence.

Guard replay 1620 cells: before 1363 PASS, 144 compile_only, 113
run_fail; after 1372 PASS, 144 compile_only, 104 run_fail. Nine
historical failures removed, no added failures. The nine historical
return-promote.c failures already passed v60r; all 36 applicable
return-promotion cells pass the candidate. No test exclusions.

Next group: all 30 historical va-arg-{2,9,10}.c failures reproduced
on v60r. Instrumented va-arg-2 probe fails f5 at strlen, observed 2,
expected 11; caller changes the left half instead of the address half
of a byte pointer stored in an outgoing stack argument. Diagnosis
only, not a completed variadic or pointer arithmetic repair.

Evidence: $HOME/tmp/gcc-smallest-first-v60g.0NFRhx4h,
aggregate-stage2-v60s, aggregate-guards-{before,stage2}-v60s,
aggregate-oracle-{before,stage}-v60s, aggregate-installed-v60s,
nested-copy-rtl-v60s, replay-9-before-v60s, replay-10-before-v60t,
varargs-probe-v60t. Installed compiler-only install-v60s/local.tar.gz
SHA256 50df2e1a24e238d9a9ca45b3273e2151828f8fe3942e54e62a2f0eb70a0785de.
cc1 SHA256 5cbf9f89fefc058b7f92823e7c1a1cb66ff437e05931f4825563e5f43a42f0f5.
Unchanged libgcc.a SHA256
146472ccdf554efbce5df07aad61cc5f9c6d76c4c51eeaf8197b3020afcf3a77.
No DAIMOS change or whole-matrix rerun claimed.
