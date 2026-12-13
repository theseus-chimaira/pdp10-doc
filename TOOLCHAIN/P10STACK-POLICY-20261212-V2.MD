# Host DLINK automatic runtime stack sizing V2

2026-12-12. Installed host toolchain feature. `dlink --stack-auto -b 020 -o out.dxr inputs...` derives a conservative runtime stack bound from the final relocated instruction stream, after layout, symbol resolution, folding and veneer relaxation. The result is stored in the canonical DXR header. The option is mutually exclusive with `--stack-words N` and requires ordinary DXR output at 020, not XIP, extended addressing or MRES packaging. Unknown bounds fail before opening the output file. The native linker is unchanged; explicit `-S WORDS` remains available for native builds. No changes to resident kernel state or process metadata.

## Analysis contract

The host-only private module p10stack-policy-v20261212-2.inc is identical in the DAIMOS-owned host linker and daimos-tools bootstrap linker. The previous Python build wrapper was removed. It decodes direct control flow and both possible skip/jump successors, summarizes reachable callees, charges PUSHJ/PUSH and fixed equal-half ADD/SUB frame adjustments, and tracks balanced returns and stack height at joins. Recognizes compiler BLT save/restore idioms with bounded endpoints and single predecessor setup, and KCC argument-home return relocation through AC6. The kernel uses its own stack. Unknown indirect calls/jumps, recursion, unsupported instructions, inconsistent heights, dynamic frame adjustments and bounds over 1024 are rejected. This is sizing Policy for trusted, ABI-conforming, non-self-modifying code, not an arbitrary machine-code verifier: general data-pointer aliasing of SP, code, return addresses and unallocated stack is outside the proof. Other programs retain the default reservation until qualified.

## Results

| Utility | Compiler | Derived words | Observed maximum runtime words | Peak logical VM words |
|---|---|---:|---:|---:|
| CAT | GCC | 86 | 86 | 2048 |
| CAT | KCC | 93 | 93 | 2048 |
| CMP | GCC | 95 | 91 | 2048 |
| CMP | KCC | 102 | 99 | 2048 |

All four builds use --stack-auto, replacing 256-word manual declarations. Native PDP-6 96KW SIMH acceptance: CAT GCC 26/26, CAT KCC 26/26, CMP both 44/44 (including fixtures and shell tests), all D6FS CLEAN; no observed stack violations. Initial KCC CAT run had a DCS port conflict, retried with fresh ports and passed. Integrated C output byte-identical to native-tested prototype in all four cases. Both linker implementations pass 7 known-bound and 15 unknown-bound fixtures, unchanged-output and conflicting-option/base cases; installed linker repeats these tests. Canonical DXR 21 negative controls, strip 29 cases, PURE address checks pass. No full fresh kernel build or KA10 system qualification in this task.

Installed DLINK SHA256 9a47fab6200d9365d8ab2e9bc6337a2258d3e72f341463e54c4d65e2a70c4212. Tests live in daimos-testkit/tests/host/stack-policy-v20261212-1 and existing CAT/CMP validation drivers. Evidence HOME/tmp/stack-policy-v20261212-1.fSeE81.
