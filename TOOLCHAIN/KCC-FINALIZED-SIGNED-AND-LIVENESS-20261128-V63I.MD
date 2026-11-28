# Native KCC v63i: finalized signed extension and local liveness

Compiler 76c53d5, parent 41cabb6. DAIMOS-testkit 21f28d6;
PDP10-testkit 1608aac7.

KPCODEB (numeric version 11) retains the version-10 record layouts and
explicit flush boundaries. KOPT now retains an entire finalized block
in a union overlaying its existing 2048-word record buffer. Inside
a block only short PCODE and symbol records are read, into a separate
32-word member of the overlay. Native KOPT BSS remains 4908 words;
no separate MAXCODE array is added to the process image.

The common cclate-v63i.h matcher is used by integrated KCC and KOPT.
It relocates the exact repeated signed-extension idiom, the copied
signed-extension LSH/ASH conversion, register and constant temporary
substitution in plain arithmetic/logical operations, complement
folding, AOS/SOS result forwarding and selected MOVE/MOVEM folds.

A temporary is removed only when an unconditional local overwrite
proves death before a read or a conservative barrier. The live-out
mask is an explicit argument to the matcher; production callers
currently supply all 16 ACs live. No claim is made that an unassigned
virtual register is necessarily dead. Calls, skips, indirect addressing
and unknown operations are conservative barriers. The local proof
does not yet span blocks or analyze a complete control-flow graph.

## Static native image plus BSS (36-bit words)

| Phase | v63h | v63i | Delta |
| --- | ---: | ---: | ---: |
| KCC | 6268 | 6300 | +32 |
| KCPP | 30466 | 30522 | +56 |
| KPARSE | 65431 | 65552 | +121 |
| KGEN | 74018 | 73741 | -277 |
| KOPT | 27668 | 28446 | +778 |
| Total | 203851 | 204561 | +710 |

The v63h baseline was rebuilt with the same toolchain and reproduced
its earlier sizes. The hosted compiler's more conservative code
generation affects the native build of otherwise unchanged phases.
KGEN saves 277 words, but KPARSE now exceeds 65536 by 16 words, and
KGEN by 8205 words. These are static footprints only. The native
compiler has not been executed or its peak dynamic RAM measured.

## Validation

- 236 differential compilations, 188 byte-identical; 48 optimized
  outputs differ. Unoptimized comparisons are identical.
- 26 successful PDP-6 program executions, eight expected existing
  parser rejections and no new guest failures.
- Integrated versus split compiler phase gate: 80/80 passed.
- 31 malformed operation records, six malformed block streams and
  two incompatible stream versions rejected.
- Direct matcher tests cover signed extension widths 1..18,
  repeated sequences, ring wrap, invalid masks, live-out masks,
  local overwrite, skipped overwrite, calls and intervening reads.
- KPCODE transport bytes 61995927 -> 61992597.
  Generated assembly instruction lines 443717 -> 444188 (+471,
  about 0.11 percent). No runtime speed claim from this count.
- All five native DXRs build and link.

Evidence: HOME/tmp/kcc-late-v63i.V3ESNS (native.log, native-base.log,
test.log, phase.log and staged local.tar.gz).
Final differential evidence: HOME/tmp/kcc-late-v63i.te5h8u69.
Archive SHA256:
74830033e963734d2a32bfe5ac38591536e0dc1e17bf3fb733a7e923a09a8239.
Installed bootstrap unchanged.

Remaining: producer-side test-copy, index displacement, mask/zero test,
SETZB/SETOB and copied-address stack/double-word folds, plus optjrst
and foldtrna. Do not transfer the existing reg_live_before_change
heuristic as a general liveness proof: its end-of-block and conditional
overwrite assumptions are not sufficient. A later change should
establish sound live-out facts at specific generation boundaries
or prove both paths of a conditional skip, then measure the generated
code cost as well as native stage sizes.
