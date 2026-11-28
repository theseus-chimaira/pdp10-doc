# KCC v62i: KPCODE3 symbol operand lifetime

KCC 72f60ef, testkit 85b43ebc; parent KCC 1e8b4c4 (v62h).
KGEN's realcode() passed every Pptr to emit_symbol(), even when the
addressing mode did not use a symbol. Optimized ccpp.c exposed a
heap-use-after-free: GDB identified Ptype=026 (PTA_RCONST|PTF_IMM),
and AddressSanitizer traced the pointer to a previous KIR graph's
local symbol freed by clear_graph(). The integrated compiler does not
read this inactive field. Retaining old graphs would waste memory
and would not correct the operand contract.

Use the existing contiguous mode range PTA_MINDEXED through PTA_PCONST
(masking addressing flags) for symbol-bearing operands only. All other
modes serialize symbol ID zero without reading Pptr. The low-level
writer rejects mismatched pointer/ID pairs in symbol-bearing modes and
nonzero IDs in other modes. No KPCODE3 layout or version change, no
extra per-graph storage, and no reader or integrated compiler change.

## Verification

- Original optimized ccpp.c KIR stream: baseline crashes under ASan;
  repaired KGEN completes with no ASan/UBSan diagnostics (leak detection
  disabled). KOPT output byte-identical to integrated assembly, 231428
  bytes. This is a host-built split-phase test, not native guest execution.
- Registered KPCODE format regression: correct missing symbol pointer
  in the original fixture, verify stale inactive pointer, ID mismatch,
  and 40 addressing-mode/flag combinations. Candidate passes; parent
  fails at the stale-pointer structured-record test (exit 6).
- Full registered phase-byte-identity test: all 39 optimized cases and
  wide-string/target-float transport checks complete. The unoptimized
  suite stops on first source cc.c: three FP helper .extern directives
  are emitted in different order. Independent v62h replay shows exactly
  the same discrepancy; v62h/v62i split assembly is byte-identical.
  The strict identity check has not been weakened. The remainder of the
  unoptimized suite and full simulator matrix were not executed here.

## Native build and RAM

All five native phase executables cross-compile, assemble and link using
installed v62h KCC, in an isolated versioned native build directory.
Existing compiler warnings remain (five warnings reported). Matched
PDP-6 object text sizes: cckpout 866 -> 880; cckpwrite 413 -> 426.
Matched linked KGEN (same other objects and link order): text 74788 ->
74815, data 1098 and BSS 3037 unchanged; total 78923 -> 78950 words.

DXR2 header-derived loaded words (text+data+BSS, excludes load base,
kernel, stack and heap):

| Phase | Installed old image | v62i candidate |
| --- | ---: | ---: |
| KCC | 6270 | 6268 |
| KCPP | 29430 | 30464 |
| KPARSE | 59719 | 65408 |
| KGEN | 77800 | 78950 |
| KOPT | 22805 | 22502 |

KGEN cannot fit on a 64K machine even without the kernel and heap.
KPARSE has only 128 words below 64K before these costs. These larger
installed-to-candidate changes include intervening compiler versions,
not solely the v62i fix. No native image installation or guest execution:
preserve existing bootstrap while addressing the independent RAM blocker.
A complete native bootstrap candidate (five DXRs, four runtime files,
and two DAIMOS libc files) is staged, not installed, in
install-candidate-v62i/local.tar.gz under the evidence directory.
SHA256: 6da7f0db93d906f81e6edb4877a374b2c891bc3d8fc15858cc622272928c8171.
The Unix-hosted integrated KCC executable does not include the changed
serializer modules and is unchanged. No DAIMOS source changes.

Evidence: HOME/tmp/kcc-kir-crash-v62i.cE6QMG (asan.log,
asan-fixed.log, gdb-asan.log, format-mode-matrix.log, phase-full.log,
cc-noopt-baseline/, native-size/, native-build-v62i/). Next: strict
noopt phase declaration-order identity, then native phase sizing and
full-word relocation design. Do not mask failures or increase graph
retention to avoid the original crash.
