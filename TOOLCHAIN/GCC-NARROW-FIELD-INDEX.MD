# Narrow field values used as array indexes

GCC fe435941 corrects generic inner-reference expansion when a narrow
field value contributes to an address sum. With an unoptimized pointer
parameter held in memory, retaining the non-validating adjust_address_nv
path under EXPAND_SUM can leave an invalid memory-held pointer inside
the ZERO_EXTRACT word address. Virtual-register instantiation then
fails. Legalize that word address through adjust_address; retain the
inert path for EXPAND_CONST_ADDRESS and EXPAND_INITIALIZER. This does
not change native narrow-field packing or initializer coordinates.

The old compiler reproduces the ICE; the correction passes all 44
admitted GCC semantic profiles across PDP-6, KA10, KI10 and KS10.
The testkit fixture gcc-field-array-index.c checks all nine bits of
the indexed character and preserves adjacent fields. The combined
PRE, BLT and field compiler repeats the 44/44 passes.

KCC 4dee0e5 independently matches the DAIMOS bootstrap fread definition
to the size_t declaration. GCC compiles cckirread.c and
runtime/daimos-bootstrap.c for all four targets at O0, O1, O2 and Os
(32/32), using the integrated project-source runner. This is assembly
generation, not native self-host qualification.

Testkit 2cb81896 integrates the source-export modes, comparison tools,
field regression, and fixed-memory RTL tests. The 39 focused Python
unit cases pass in a foreground signal environment. The existing
manual-root gate remains closed: the live registry had 1006 manual
roots while the reviewed contract lists 52, both before and after the
integration. No unreviewed root was admitted. The accidental archived
build/install-script and error-ledger deletions and malformed JSON
inventory change were excluded.

Evidence: HOME/tmp/blt-review.zTraii (combined.log,
integrated-source/results.tsv, integrated-field/summary.txt).
The source revisions have been integrated into the production branches;
host installations and cold full sweep are separate acceptance steps.
