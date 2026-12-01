# Native KCC v65b: streaming KIR strings

Compiler 26471a9 (parent f2b7c10), testkit 7814d54.
KIR7 wire format remains byte-identical. The writer streams string
payloads in the existing 510-octet chunks without an INT[512] staging
array. The reader retains only the largest fixed record (54 words)
and reads string octets directly into their graph-owned destination.
Reject oversized fixed records, truncated string data, invalid IDs,
offsets and nonoctet payload values. Require empty EXTEND.

Measured generated local stack reservations:
writestring 516 -> 4 words (-512);
kir_read_next 519 -> 61 words (-458).
These are function frame sizes, not measured whole-process peaks.

| Phase | v65a | v65b | Delta |
| --- | ---: | ---: | ---: |
| KCC/KCPP | 34952 | 34952 | 0 |
| KPARSE | 61056 | 61059 | +3 |
| KGEN | 61172 | 61203 | +31 |
| KOPT | 28547 | 28547 | 0 |
| Total distinct images | 185727 | 185761 | +34 |

Image plus BSS in words. The 60K static target remains satisfied.
196 four-stream identities, 22 PDP-6 execution tests, seven
malformed/truncated input rejections, 80 integrated/split gate.

Native full DAIMOS PDP-6 execution: KCC-built v65a compiled a
two-function program and produced assembly, 2/2 probes. The v65b
candidate compiled that program and the 1202-byte string fixture
on the same 256K configuration, 3/3 probes. Guest output existence
and status verified, not guest assembly byte identity or self-host.
The image build needed source-matched pdp10-objdump (installed
version lacks MRES resident size); disable simulator display and
console devices in the isolated boot configuration. Kernel source
unchanged. Startup stack reservation is 1024 words; 64K physical
operation and peak heap/stack remain unverified.

Evidence HOME/tmp/kcc-kir-stream-v65b.8ATHvL (native.log,
test.log, phase.log, stage.log, native-report.md, native-run/);
v65a native evidence HOME/tmp/kcc-native-execution-v65b.eTecfE.
Staged archive local.tar.gz SHA256:
f03dc5d659b60784627303e30ea6ff7b0093ac8db0e409463fd54db387003dec.
The installed bootstrap remains v65a pending GCC validation.

## Test ownership update (2026-12-01)

The standalone suite now resides in `pdp10-testkit/misc/validation/kcc-kir-stream-v65b`. Replay with the original base and candidate revisions passed 196 four-stream identities, 22 PDP-6 executions and seven malformed/truncated record rejections. This does not constitute a new DAIMOS guest boot test.
