# DSH native Environment and RUN encoding (V65)

Private experiment based on V64. V54 remains the accepted production
baseline. No language, worker protocol, kernel ABI or allocator policy
change. The native GCC path replaces three C encoders with two
assembly routines. The existing portable C implementations remain
in the generated source for host/KCC builds.

## Implementation

The native Environment encoder consumes the one-word variable
descriptor directly. It validates the name/value lengths and nonzero
payload pointer, computes the exact NAME=VALUE record size, and
refuses requests exceeding the 192-word RUN limit. If the supplied
output capacity is insufficient, it counts without writing.

For a complete record, copy full name words and retain the optional
partial final name word. Insert the SIXBIT equals character, then
shift the value words into the name's remaining space using a
single carry word. Use bounded positive IDIVI for word counts.
A PDP-6 logical shift of minus 36 produces zero; this handles the
aligned case without a C full-width shift. The input variable
payload is canonical zero-padded SIXBIT, as required by the
existing variable representation. Do not copy beyond its actual
name/value extents. Only six preserved accumulators are saved.

The native plain-record and pathname entry points share one
implementation, retaining distinct typed C declarations.
Both actual callers supply a length word followed by packed
SIXBIT payload, without lexer mask words. The routine validates
the native length (0..66), checks the 192-word ceiling, and uses
one bounded BLT when the supplied output capacity is sufficient.
Count-only calls need no output address. It uses no saved
accumulators or local stack frame. Actual shell operands remain
limited to 64 characters. This private native implementation is
not a general lexer-record copier.

The RUN builder, exact allocation on wide requests, environment
slot order, path search, synchronous syscall and error policies
are unchanged. Native record append is an optional additional
experiment in the reproduction script; select it with
DSH_NATIVE_RUN_APPEND=1.

## Size

Matched GCC v260/DAS, decimal words:

| Component | V64 | V65 env only | V65 combined |
|---|---:|---:|---:|
| Executor TEXT | 5560 | 5350 | 5284 |
| Native SIXBIT object TEXT | 265 | 350 | 373 |
| Minimal initial | 11706 | 11581 | 11534 |
| Standard-111 initial | 13307 | 13182 | 13135 |

The Environment leaf is 85 TEXT words, the shared record/path
leaf 23. Both have zero DATA/BSS. Executor DATA7/BSS15 unchanged.
Resident folding saves 18 words in V64 and 22 in the combined
V65 variant. Combined net -172 initial vs V64, -491 vs V54;
1294 above the 10240 target. Minimal DXR image020111,
BSS004265, origin+stack02020 octal. Standard image027117,
BSS000360. Both overlay manifests verify. Parser window2004
unchanged; initial rounded extent12288. No new VM page saving.

## Qualification

Standalone native GCC fixture tests all 4225 name/value length
pairs (3847 valid combined lengths, 378 rejected), exact
payload and padding against a character-based oracle, capacity
and RUN-ceiling refusal, and invalid metadata. Record/path leaf
checks all 67 native lengths and all short capacities, guards,
exact copies and invalid lengths. Full SIMH passes. Curated
AAP matrix covers 169 Environment pairs (all alignment residues,
boundary lengths and maximum combined length), plus the complete
record/path matrix; passes.

A separate native SIMH differential extracts the actual generated
V64 and V65 RUN builders. Seven scenarios include no operands,
mixed arguments and exports in sparse slots, exactly 192 and
193 request words, maximum 102-character Environment record
and rejection at 103 characters, and all 16 exported slots.
For each valid request, compare all output words and untouched
guard words for every capacity from zero to the exact size;
the count-only null-output calls and both overflow cases also
match. This tests the real native builder, not just its C fallback.
No standalone native KCC shell test.

| Completed candidate guest suite | Probes |
|---|---:|
| Minimal, KCC kernel | 120/120 |
| Minimal, GCC kernel | 120/120 |
| Standard-111 | 139/139 |
| FG raw/cooked | 18/18 |
| Storage/redirection repeat | 16/16 |
| Substitution | 17/17 |
| Worker framing/budget | 20/20 |
| Observed wide | 10/10 |
| Observed nested | 25/25 |
| Total | 485/485 |

Nine completed candidate disks CLEAN. Fresh V64 storage and
wide controls 26/26 CLEAN. Actual-terminal five functional
checks plus clean HALT/zero stalls/drops pass. Initial V65
storage attempt passes 12 then HALTs at PC004366 while entering
WAIT after background CASE, the known V42 root-specific critical
device-loss site. V64 and V65 repeat both pass16/16. Original
failed evidence retained; immediate I/O cause undiagnosed.
Do not count initial attempt as a successful suite.

## Runtime

| Parent measure | V64 | V65 |
|---|---:|---:|
| Wide BRK | 13018 | 13018 |
| Wide VM | 13312 | 13312 |
| Wide SP | 11598 | 11587 |
| Nested BRK | 12840 | 12840 |
| Nested VM | 13312 | 13312 |
| Nested SP | 12106 | 12091 |
| Nested reserve | 182 | 197 |

Fresh matched V64/V65 wide; V64 nested retained. Wide workers
110602->105346 user instructions (-5256, 4.75 percent), not
elapsed time. Exact v34 no-reload PASS all three observed
sessions: parent2869 words/29 READ, workers2435/23. No change
in overlay reads. Standard PS14336 words, same as V64,
momentary measurement not high-water.

V65 private candidate; V54 remains accepted. Full pressure,
native KCC shell, DTFS/TSFS, worker full compatibility and
root fail-stop gates remain open. Pre-existing READ S6REC file
defect not addressed. No production source, compiler/kernel,
installation or commits.

## Evidence

    HOME/tmp/dsh-env-v65.2EdonJ
    HOME/tmp/dsh-env-native-v65.nZ0FsJ (Environment only)
    HOME/tmp/dsh-env-native-v65.cvLipy (combined SIMH/AAP)
    HOME/tmp/dsh-run-native-v65.cE9k7j (actual builder differential)
    HOME/tmp/dsh-env-link-v65.zbQEn2 (Environment only)
    HOME/tmp/dsh-env-standard-v65.nyGSkG (Environment only)
    HOME/tmp/dsh-env-link-v65.F4sGch (combined)
    HOME/tmp/dsh-env-standard-v65.OSAfs5 (combined)

Testkit tests/experiments:
daimos-dsh-env-pdp6-20261207-v65.s,
daimos-dsh-run-append-pdp6-20261207-v65.s,
daimos-dsh-env-native-20261207-v65.c and .sh,
daimos-dsh-run-native-20261207-v65.c and .sh,
daimos-dsh-env-link-20261207-v65.py and .sh,
daimos-dsh-env-standard-20261207-v65.sh.

    minimal DXR 50e48ae834dc21630519383ff9a8b9df3c7843696c1a70a9805e3054a06d6458
    DSHOVL02    95dd6f1d04e63683963ba28932477bc731a09d92192803c35a44f6e871e0055f
    standard    7d9787d1413da4a0e1ff915e50fa147372f26414c912ca9e27ac965f5e5f48e0

    edcore-dsh-live-v4-kcc-off.Nd6ouy
    edcore-dsh-live-v4-gcc-off.ixs806
    edcore-dsh-live-v4-gcc-on.mcy6uu
    edcore-dsh-live-v4-gcc-off.GlSl37
    edcore-dsh-live-v4-gcc-off.5gtmvm
    edcore-dsh-live-v4-gcc-off.98sUNd
    edcore-dsh-live-v4-gcc-off.VFPQZG
    edcore-dsh-live-v4-gcc-off.SHyTDS
    edcore-dsh-live-v4-gcc-off.uVVJ7Y

    edcore-dsh-live-v4-gcc-off.ntuBlt (V64 storage)
    edcore-dsh-live-v4-gcc-off.tn9TtA (V64 wide)
    edcore-dsh-live-v4-gcc-off.VvGxLz (V65 initial root HALT)

Actual-terminal evidence under terminal-v65 in experiment root.
Active tasks in DAIMOS TODO_USERSPACE.MD and kcore-todo.md.

## V202 production integration (2026-12-09)

Both native leaves are integrated into regular GCC DSH. Ordinary RUN
and pipeline workers additionally share descriptor probing and packet
completion. See DSH.MD V202 for current production measurements and
qualification; the private V65 numbers above remain historical.
