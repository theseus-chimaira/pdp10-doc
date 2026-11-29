# Explicit native record field alignment (v60k)

GCC `6fdb662f` makes byte-pointer address construction, expression
layout and static constructors respect declared field bit positions in
explicitly aligned native records. The shared predicate accepts native
9-, 18- and 36-bit field widths with constant byte-aligned positions
and sizes, excluding bit-fields. It recognizes explicit field alignment
as well as explicit type alignment. Non-native packed layout paths are
unchanged.

The original alignas-frame-byteptr-v1.c regression failed all four
PDP-6 optimization profiles: the generic record layout was correct,
but the target's native-byte packing walkers discarded alignment gaps.
The static constructor also needs to account for padding before
flushing a partial word. Whole-word gaps can be reserved directly;
partial gaps must be emitted through the byte buffer. This preserves
the declared object extent rather than allocating an extra word.

Testkit `da21186d` adds gcc-aligned-native-record-v60k.c. It checks
static and automatic member addresses, read/write access, object size,
consecutive initialized array records, and partial designated
initialization. The original and initial new regression failed all
48 baseline cells. The final expanded regression and original pass
all 48 candidate and installed cells. The emitted initialized record
occupies two words and its two-element array occupies four words.

The first experimental predicate missed explicit member alignment
because the aggregate TYPE_USER_ALIGN flag was not retained. The
second candidate passed runtime checks but allocated an unnecessary
trailing word. Neither was installed. The final candidate recognizes
DECL_USER_ALIGN and completes the trailing padding before flushing.

Broad before/after comparison: 580 cells per compiler, 448 PASS,
72 compile_only and 60 pre-existing run_fail, with identical per-cell
outcomes. This is a targeted comparison, not a full matrix sweep.
No runtime library or DAIMOS kernel changes.

Evidence under $HOME/tmp/gcc-smallest-first-v60g.0NFRhx4h:
aligned-record-before-v60k, aligned-record-stage-v60k-v3,
aligned-record-guards-before-v60k, aligned-record-guards-stage-v60k,
aligned-record-installed-v60k, install-v60k.
Compiler-only local.tar.gz SHA256:
f29d19ea641482b6e98a351544cf0e1726a002b9903acc7e918041a799e1f24b
Installed cc1 SHA256:
e0e53965796120dc932d1d3c3c5dcb86ee4701b3ba479d924bb9d6812a5e7cee
