# PDP-6 native double representation and arithmetic feasibility v70

Task F1 CLOSED within the bounded machine-characterization domain.
Task F implementation and integration remain OPEN. The chosen native
arithmetic mode is selected by explicit -march=pdp6 or -march=166;
no additional floating-point switch. This decision supersedes the
format-split assumption in GCC-PDP6-NATIVE-FLOAT-FEASIBILITY-20261204-V53.MD
and the v55 task status. GCC and production toolchain unchanged.

## Physical Type 166 arithmetic

References: DEC F-67 vol. 2, FAT/FMT/FDT/EMNF and DST flow diagrams;
SAIL 10TO6.TED historical differences; AAP emu/apr.c; SIMH
PDP10/kx10_cpu.c; the existing independently checked price references
P10PERF-PDP6-PRICE-FP166-20261203-V1.MD and
P10PERF-PDP6-PRICE-FPADD-20261203-V1.MD. The original manual was
not retrieved anew in full; prior documented flow derivation and
indexed Stanford text were used. No physical hardware qualification.

Type 166 long floating opcodes 141/145/151/155/161/165/171/175 take
single-word operands and store physical AR and MQ. AC+1 is not an
input except when explicitly addressed as E. MQ0 is a redundant
sign, MQ1-35 physical low bits. Do not equate every long result
with a correctly rounded canonical double. Witnesses in octal:

| Operation | AC | AC+1 |
| --- | --- | --- |
| FADL 1 + 2^-27 | 201400000000 | 200000000000 |
| FADRL 1 + 2^-27 | 201400000001 | 200000000000 |
| FMPL 1 * (-1) | 576400000000 | 400000000776 |
| FDVL 1 / 3 | 177525252525 | 000200000000 |

FAT aligns signed fractions at the larger decoded exponent and
discards the smaller beyond gap 63. FMT computes the exact signed
product, with eight residual E sign-extension bits in MQ before
normalization. FDT constructs quotient and signed remainder from
abs(x)<<28 divided by abs(y), where x/y are signed fraction integers.
Divide failure (zero magnitude divisor or abs(x)>=2*abs(y)) preserves
the destinations and sets overflow. FDT1/NRT0 shift the physical pair
right twice. EMNF NRT0.1 tests AR and MQ1 for zero, not all low bits;
NRT2 stops on sign/AR9 disagreement or FP HALF. NRT3 checks exponent
range; rounded forms increment AR at NRT5 and repeat normalization
once, retaining MQ. Exponent field wraps, overflow is sticky. These
are historical nonideal results, not IEEE or canonical D rounding.
The ordinary scalar controls and all long/memory/both-result forms
use the same corrected PDP6-only SIMH normalizer. FSC scales even an
exponent-only zero word; ASH/ASHC/LSH/LSHC decode count -256 correctly.
ASH/ASHC retain sign, check discarded bits and raise overflow even
when all fraction bits are exhausted. ASHC has 70 payload bits plus
redundant sign, LSHC shifts all 72 raw bits.

## Qualification

All independent reference checks and cross-emulator checks below pass
in the explicit sampled domains (ordinary and selected noncanonical
raw operands, all forms and tested EA classes, not exhaustive).

| Test | Cases per backend | Candidate |
| --- | ---: | --- |
| ADD/SUB/MUL, 24 forms | 6192 | v65 |
| ADD/SUB/MUL EA/seed sweep | 1920 | v66 |
| FDV, eight forms | 1232 | v66 |
| FSC/ASH/ASHC/LSH/LSHC | 768 | v67 |
| FDV EA/seed sweep | 640 | v67 |
| Original long results | 128 | v67 |
| Four-MUL exact magnitude | 136 | v67 |
| Native DIV single-digit | 124 | v67 |
| Normalized radix-2^35 digit | 284 | v67 |
| Rounded normalized quotient (54,62 bits) | 384 | v67 |
| Complete signed canonical MUL/DIV (54,62 bits) | 1708 | v67 |

SIMH v64 failed 134/6192 FAM cases and 105/768 supporting cases.
The intermediate v66 supporting test failed seven overshift overflow
cases with negative sign and all-one original fraction; v67 fixes
those without guest workarounds. The v65-v67 candidates preserve
non-PDP6 source: KA10/KI10/KL10/KS10 preprocessed code identical to
264563e after normalizing source filename. No new later-CPU runtime
sweep. All 108 full signed v69 test images are byte-identical across
AAP/SIMH. v69 checks exact output words, seven callee-saved ACs and SP.
Testkit script ownership: 739 scripts, zero issues.

## Storage decision and runtime design

Retain existing canonical packed D-compatible C double, 62 significant
bits. Positive packed value is exponent field (excess 128) followed by
62 magnitude bits; split at 35 continuation bits, two 36-bit words.
Negative is two's complement of the 71-bit packed value, with copied
sign at low-word bit 0 (hardware bit numbering). Zero is two zero
words; normal magnitude starts at 2^61. Existing exponent wrap and
round-to-nearest-even software result policy retained. This stored
representation is distinct from arbitrary native AR/MQ output.

Two separately normalized floats offer at most about 54 useful bits
with nonuniform precision and complicated cancellation, scaling and
canonicalization. A packed 54-bit candidate merely leaves eight low
payload bits zero. It still occupies two words. The alternative
native integer kernels demonstrate identical resident size and close
execution cost at 54 and 62 bits, so reducing precision is unjustified.
Do not require a separate floating ABI tag, constants, varargs or libc
format solely because the architecture selects new code. F2/F6 must
prove the compatible interfaces and archive selection; the independent
native71/raw72 integer ABI axis is unchanged. Base/default retains
portable helpers. -mtune must not select a different runtime.

MUL: use two radix-2^35 positive magnitude digits; four native signed
MULs give exact products because each digit fits a nonnegative word.
Accumulate four output digits by carry propagation through 36-bit
ADDs, clearing the redundant sign bit. The exact product kernel is
21 instructions including return, no local data/stack temporaries.
Normalize the top two digits, incorporate the next digit and all
sticky bits, round to nearest even and repack sign/exponent. The
full v69 prototype saves AC10-16 and restores them and SP.

DIV: normalize divisor to a two-digit positive magnitude with high
digit >= B/2, B=2^35. Reduce dividend so the ratio lies in [1/2,1).
For each quotient digit use native DIV on remainder high/low divided
by divisor high; clamp to B-1 if high digits equal. A native MUL of
estimated digit and low divisor digit followed by signed subtraction
constructs the new remainder. Add divisor and decrement estimate
while negative (at most two corrections by normalized digit bound).
Two digits deliver 70 fractional bits. Remaining nonzero remainder
is the sticky bit for nearest-even rounding. 24 instruction digit
kernel, 35 more for the normalized quotient/rounding kernel, two
native DIV and two MUL in the ordinary non-clamped path. Actual
signed prototype handles sign, exponent, packing and callee saves.

## Actual assembled size and nominal timings

Separate complete signed prototypes, no shared text accounting:

| Member | Portable installed words | 54-bit | 62-bit |
| --- | ---: | ---: | ---: |
| MUL | 277 | 121 | 121 |
| DIV | 216 | 122 | 122 |
| Combined | 493 | 243 | 243 |

All have zero data/BSS; sizes include actual DOBJ text/literal pools.
The 250-word reduction (50.7%) is prototype versus installed archive
members, not a shipping compiler/runtime change. Native callee-save
and calls require transient stack; complete stack high-water comparison
and member extraction/sharing optimization remain F5/F8. The 54/62-bit
prototypes use identical code lengths and differ only in rounding masks.

v70 matched-control pricing uses the same 12 signed input pairs exactly
representable at both precisions, exact output and ABI checks, including
call/return under the same nominal AAP V2 convention as v42/v43.

| Member | Portable 62-bit mean ticks | 54-bit mean | 62-bit mean |
| --- | ---: | ---: | ---: |
| MUL | 3521014 | 610556 | 613796 |
| DIV | 7768093 | 710315 | 694436 |

62-bit prototype aggregate call costs 7365553 and 8333237 ticks;
portable 42252179 and 93217119. Speedup 5.74x and 11.19x on this
sample only. Model SHA256
33c65aac396d2b00949e34906201e53764a90eca5f1edbf8d2542101bd367593.
Installed 71-bit libgcc SHA256
00c927d7121ffdd964116bedf062541c13843b46666abd14c993451b93b1a95d
(matches v43). No hardware timing, worst-case bound or raw72 profile
claim. Existing ADD/SUB and NEG portable members occupy 302 and 46
words; optimizing them and full noncanonical/exceptional runtime
behavior is F5 work. Full compiler constants/folding, SF/DF/int
conversions, selection and linking still require F2-F9.

## Reproduction

Permanent pdp10-testkit fixtures (manual SPECIAL_TESTS.tsv entries):
`test-pdp6-long-fp-v61.py`, `test-pdp6-fdv-v64.py`,
`test-pdp6-fam-v65.py`, `test-pdp6-fp-support-v65.py`,
`test-pdp6-df-limbs-v67.py`, `test-pdp6-df-digit-v68.py`,
`test-pdp6-df-rounded-v69.py`, `test-pdp6-df-profile-v70.py`.
Use `$PDP10_PREFIX`, `SIMH_PDP6` pointing to private v67, and TMPDIR.
Strict mode defaults; FAM/FDV also have --address-sweep.
Evidence under HOME/tmp:
- pdp6-fam-v65.5h2p_w36 (6192), .fww_dtzk (EA/seed).
- pdp6-fdv-v64.f4kvxtxv (1232), .565kt9jb (640).
- pdp6-fp-support-v65.zwvn_cgw (768), .rn0xlrq9 (baseline),
  .sl02i9lu (v66 intermediate).
- pdp6-long-fp-v61.dq3gcy_h (128).
- pdp6-df-limbs-v67.b5e0zjp5, pdp6-df-digit-v68.9voy90xa.
- pdp6-df-rounded-v69.3n7f5zyq (AAP), .u8d3a7vv (SIMH).
- pdp6-df-profile-v70.skkuzpcv (size, profile and control logs).
- pdp6-fp-isolation-v70.8UKtFfDD (preprocessor controls).
- pdp6-simh-fp-v67.XGDMKoEs/pdp6-v67, SHA256
  5c40e9bc57c3cf50606dfd95f7bd619d5197749b93caa6d67875b56d537d43fe.

No production installation, GCC implementation edits, commits or
pushes. Task F1 concluded; F2 architecture contract and implementation
selection next. Tasks F and G remain open.
