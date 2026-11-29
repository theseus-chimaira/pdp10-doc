# Native KCC v63y: private compact parser NODE and chain runtime

Compiler c88a0d3, parent b1aa41d; DAIMOS-testkit f8f4c64.
See KCC-PARSER-ARGV-20261129-V63X.MD and current relocation policy.

NODE.n_var3 is backend-only (Nendlab and Nscnext). Omit it from
the private parser layout and constructor. All parser translation
units use PARSE variants in host cross-build and native build recipes.
Other phases retain their NODE layout. KIR is field-wise serialization;
KPTA, KIR3 and KPCODED unchanged. Native NODE is six instead of seven
words. Static 100-node array saves 100 words; every 100-slot overflow
block saves 100 words too. No capacity reduction. Net node change
107 static words. Omit unused KOPT-launch helper from parser chain
runtime (64 words) and unused debug-file setup/storage (65 words).
The full runtime remains in KGEN. Debug builds retain debug filename.

| Phase | v63x | v63y | Delta |
| --- | ---: | ---: | ---: |
| KCC | 6300 | 6300 | 0 |
| KCPP | 33673 | 33673 | 0 |
| KPARSE | 61638 | 61402 | -236 |
| KGEN | 70450 | 70450 | 0 |
| KOPT | 29257 | 29257 | 0 |
| Total | 201318 | 201082 | -236 |

Static DXR image plus BSS, 36-bit words. Other four DXRs byte-identical.
Cumulative v63t savings 3117 words, zero KCPP growth. KPARSE meets
hard static limit by 38 words; 4134 words static headroom within 64K.
Still 866 words to approximately 5000 headroom and 4058 to soft
limit. Combined image/BSS/stack limit remains 65536. KGEN remains
above hard static limit; deferred during parser pass.

Validation: 132 four-stream byte-identities, 12 generated PDP-6
programs, 80 integrated/split cases. Actual native node allocator
fixture verifies six-word layout, 205 live nodes, two overflow
blocks, index and cleanup. Full and specialized native chain fixtures
verify KGEN EXEC packet, optimize flag, path bounds with mock syscall.
Live rebuild matches all experimental DXRs byte-for-byte.
During development corrected debug guard placement, build-directory
collision and fixture memcpy prototype; final gates pass.
Evidence HOME/tmp/kcc-parse-node-v63y.lBh2qr (native-final3.log,
test.log, phase.log); native fixtures HOME/tmp/kcc-parse-node-test-v63y.76xXl6.
Live build HOME/tmp/kcc-parse-final-v63y.wuxOra/local.tar.gz
SHA256 d83983f66e754cb368b1c25ffdc42261bd38c68bebbe1b0aed3d133ca951b3c2.
Staged only. Full DAIMOS compiler execution and peak memory/timing
remain unmeasured. Continue parser-only reductions and cheap
KPARSE-to-KCPP relocation; approval required near ratio 0.5.
