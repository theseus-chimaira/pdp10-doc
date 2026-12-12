# PDP-6 GCC Phase H: common O2/Os indexed pair shifts V1953

V1938 combines V1933 indexed physical loads with the existing signed
indexed LSH forms for dynamic pair residuals. Use bit-36 on loads,
and -bit / 36-bit on stores, instead of materializing both complementary
counts. Retain the aligned path, raw pair semantics and physical
load/store ordering. O0/O1 lowering is unchanged.

O2-only V1940/V1941 H1024 both DAS modes PASS; 52 changed O2 objects
relative to V1933, all other levels exact. Delta resident words/model
ticks/peak stack: nofold -583/-134292671/-14, legacy -583/-134296311/-14.
No absolute losses. G462 V1942 assembly identical. O2 rank144/256,
Os12/256 deficits with 120 excess words.

Shared V1944/V1945 enables the same lowering under Os. H1024 both
DAS modes PASS; 52 additional Os objects changed, all other levels
exact to O2-only. Additional nofold delta -616/-131094746/-12,
legacy -616/-131088940/-12. Zero absolute losses. G462 V1946
assembly identical. Relative to V1923, combined nofold savings are
1313 words/326984291 model ticks/28 summed peak stack words.
Shared O2 rank150/256 (12 ties), Os4/256 (33 ties), six excess words:
Base DI Roots2 and Pair Parameter1 per ABI. O1 zero deficits.

V1943 and V1949 reuse the existing V202/V203 physical observer for
O2 and Os respectively. 32 control/candidate profiles PASS,512 marked
intervals/1584 exact ordered requests. O2 observer evidence applies to
the shared compiler by exact H object identity. Scope remains the
four marked accessor bodies and their physical requests, not all H
objects. No new observer or access policy.

Shared V1938 is the private candidate; the O2-only option remains
recorded for comparison. Absolute gates unchanged; V1809 relative
ranks are phase completion gates. Independent KCC comparison and
consolidated release still open. Production V1454 unchanged. Rebuild
using the manifest overlays on the V1892 source root.

Manifest PDP6-GCC-PHASE-H-O2-OS-PAIR-SHIFT-SHARED-20261211-V1953.json
SHA256 5970f8eca44dcbfd076dde940f1a274900b48110f028e1f990d978159a3c1064.
