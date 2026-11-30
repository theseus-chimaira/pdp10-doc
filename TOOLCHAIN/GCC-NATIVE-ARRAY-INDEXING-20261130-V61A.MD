# GCC v61a: native narrow array indexing

## Repair

The compiler previously lost the row coordinate in certain dynamic
multidimensional array loads. Exact16 array accesses also confused
architectural 16-bit byte pointers with logical packed bit pointers.
Both historical VLA fixtures stopped at narrow array accesses.

For plain native arrays, the new shared load/store expansion accumulates
all subscripts in scalar element units, including runtime VLA strides and
nonzero lower bounds. Each index is evaluated once. Native 9- and 18-bit
multidimensional arrays and named native exact16 arrays use explicit
byte-pointer arithmetic. The known selector is retained in RTL, with
LDB/DPB access patterns, memory attributes and signed result extension.
The generic load-side offset override is restricted to record members.
Packed record paths and indirect exact16 pointers are not redirected.

An intermediate candidate failed nine optimized short16 guard cells:
GCSE store motion generated register forms of the native-byte operation.
The final candidate retains the precise width in the UNSPEC and supports
register forms with low-bit truncation. GCSE remains enabled. The
intermediate candidate was rejected and never installed.

## Verification

- GCC source commit: fb84b764.
- Testkit commit: ae90d5f1.
- New gcc-native-narrow-index-v61a.c regression: 44/44 pass.
- Historical base_vla.c: 44/44 pass; vla-base_vla.c: 16/16 pass.
- Existing short16 pointer scaling regression: 36/36 pass.
- Final focused replay and installed-compiler replay: 140/140 pass each.
- Full targeted guard comparison, identical 2,796 keys: 2,088 -> 2,148
  pass, 468 -> 468 compile-only, 224 -> 164 runtime failures,
  16 -> 16 policy failures. Exactly the 60 VLA failures changed to pass.
- KL10 extended fixture compiled at O0/O1/O2/Os. Extended execution is
  not verified: the installed linker lacks extended image support.

The initial dense PDP6 O2 diagnostic image measured 0647 octal words
in the first passing staged candidate and 0420 in the subsequent
native-access candidate: 151 decimal words saved, unchanged BSS
(01005 octal). This is a staged-candidate comparison, not a measured
saving against v60z or a final full-system RAM benchmark.

## Installation and evidence

Evidence root: $HOME/tmp/gcc-smallest-first-v60g.0NFRhx4h.
Final candidate prefix-narrow-index-v61a-reg; guard runs
narrow-index-guards-before-v61a and narrow-index-guards-reg-v61a;
installed replay narrow-index-installed-v61a. The rejected run is
narrow-index-guards-stage-v61a. Archive install-v61a/local.tar.gz
was extracted into PDP10_PREFIX and cc1 compared byte for byte.

SHA256:

- local.tar.gz: ec6d2cfb5e3957f640dda850679b896b9d20dfe04fb704253a1439af9377b879
- cc1: eb386e82760f916d9b690d23d2f35788849681fc35312a1c36b7014f8d73c02b
- unchanged libgcc.a: 146472ccdf554efbce5df07aad61cc5f9c6d76c4c51eeaf8197b3020afcf3a77

## Historical closure

Deduplicated accepted-cell audit historical-closure-v61a-audit-v1.tsv:
515 historical runtime failures now pass, 8 compilation failures are
closed and 8 policy cells were retired as inapplicable. Remaining:
2,432 runtime (450 confirmed failures, 1,982 unreplayed), 236 compile,
65 link, 17 policy and 1 timeout, total 2,751. These are conservative
historical counts, not a fresh full sweep. No DAIMOS or libgcc change.

## Next defect

The 16 byte-pointer torture failures remain. Independent diagnostic
record-byte-probe-v61b shows a static record member's dynamic array
address can ignore its index, although direct stores/loads succeed.
The symbolic-base return in pdp10_dynamic_addr_expr_byte_pointer
bypasses the final dynamic-index adjustment. The indirect narrow-base
return also needs inspection for the same omission. No v61b change
has been applied.
