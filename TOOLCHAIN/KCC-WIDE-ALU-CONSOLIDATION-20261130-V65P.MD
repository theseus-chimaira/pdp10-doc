# KCC v65p: shared wide ALU generation

KCC b4e9fee; parent a4641f0; PDP10-testkit c18d585c.
Wide addition, subtraction and logical operations now share one
register-pair materialization path. The resident fast path, overlap
check, spill ordering, operand emission and independent add/subtract
label sequences are preserved. No optimizer was removed or disabled.
KIR7 and KPCODED v25 are unchanged.

Of 288 differential compilations, 280 emit byte-identical assembly
and eight retain existing rejections. All 564 wide semantic cells
match the parent (466 pass, 98 compile_only); 82 phase checks pass.
The 392 policy guard keys/statuses are identical (132 pass, 260
policy_fail). Native images link and pass DXR validation. No original
failure cohort was reclassified.

Native static footprint (decimal 36-bit words):

| Phase | Image | BSS | Total | Delta v65o |
| --- | ---: | ---: | ---: | ---: |
| KCC/KCPP | 31820 | 3464 | 35284 | 0 |
| KPARSE | 58223 | 3301 | 61524 | 0 |
| KGEN | 59490 | 1400 | 60890 | -113 |
| KOPT | 25423 | 3785 | 29208 | 0 |

KGEN saves 681 words since v65n. It remains 3546 words above the
57344-word target; KPARSE remains 4180 words above it. Retain the
64-entry producer ring and independent 256-entry KOPT window. The
v65o ring experiment and optimizer audit remain applicable. Next
architectural work is precise conservative live-out and operand
proofs, followed by family-by-family migration and removal of the
producer implementations. Reserve headroom rather than designing
around an exact static limit. Native execution and peak memory are
still unverified; 56K is not a completed milestone.

Host installed via local.tar.gz; prior binary backed up.
Installed SHA256:
e665a7f0df6b38229e51e8bff4f1cd9e3ca81556fdc9327595a7192e53f2e14f.
Archive SHA256:
de285adb1914f639aa8ec17001063f58765466a5205d8c923c1f324a4f099f74.
Evidence: HOME/tmp/kcc-stable-v65p.hhWvESxk/.
