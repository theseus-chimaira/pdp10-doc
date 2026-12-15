# p10perf source extraction: DSKFAA0 and KS10/KL10 microcode

## Recovered sources

DSKFAA0 DECSYSTEM 2020 Instruction Timing Diagnostic, version
0.1, April 1978, DEC AH-E339A-DD, includes descriptive text,
MACRO-10 assembled listing and operand data.

Source:
https://raw.githubusercontent.com/KS10FPGA/KS10FPGA/master/maindec/MAINDEC-10-DSKFA.SEQ

Original DEC licensing notice applies. The original source and
generated machine-word tables are retained locally and are not
bundled into daimos-tools.

KS10 V117 assembled microcode:
https://pdp-10.trailing-edge.com/ks_diag_gs/01/diagnostics/ks10.mcr.html

Later KS10 and KL10 original microcode sources and listings:
https://github.com/PDP-10/microcode
Recovered repository commit d5550efb39062cb3ac2cf1c2ecc37f0d4e9a6bb8.

The original DSKFA diagnostic tape also survives; the tape
image was recovered but not executed or extracted here.
The existing KLH10 DFKFB saved image remains available locally.
The corresponding original DFKFB source listing has not yet
been recovered.

## Extraction tool

daimos-tools/p10perf-source.py installs as p10perf-source.
It reads locally supplied historical listings without network
access or diagnostic execution:

    p10perf-source dskfa dskfa.seq
    p10perf-source microcode --machine ks10 ks117.html
    p10perf-source microcode --machine kl10 klx.mcr --summary

The tool is separate from the installed p10perf analyzer.
It produces JSON with source SHA256 and explicit format versions.

## DSKFAA0 timing-table extraction

The tool follows the original linked eight-word entries starting
at TABLE 031045, using assembled numeric words rather than
interpreting the unexpanded MACRO-10 source expressions.
It validates entry links, message numbering, signed correction
references, divisors and the initial timing data.

125 entries are recovered: 123 printed cases and two hidden
baseline measurements. There are 88 one-word, 32 two-word and
five three-word groups. 92 have no correction, 27 have one
correction and six have two corrections. All 123 printed labels
match the KS10 reference table after removing the final TAKES or IS.

The original diagnostic:
- repeatedly places each nonzero table word into a generated
  instruction loop, replacing Y=1 with the following address;
- appends AOJA CC,CODE to count complete loops;
- times the loop with the one-second interval timer;
- counts complete iterations and the interrupted partial loop;
- computes integer nanoseconds per iteration;
- adds/subtracts other raw timing measurements, divides by
  the specified factor and clamps negative results to zero.

For example, case 1 derives the clock delay from the difference
between 35-place and 15-place LSH measurements, divided by 20.
Index/indirect cases subtract a hidden MOVEI baseline.
The MUL diagnostic uses an explicit initialized multiplier
sequence rather than an arbitrary integer multiply.

CACHE begins at 035000 and CODE at 035104. The listing sets the
end of the generated loop to CACHE+512 decimal with cache
allowed, CACHE+2000 decimal with cache inhibited. Thus 444 or
1932 words are available for the repeated groups before AOJA.
The current extraction corrects the reversed cache polarity and
interprets the two-digit P,S fields in byte-pointer listings correctly.
Use p10perf-dskfa for loop construction and measurement arithmetic.
The current calculator requires schema p10perf-dskfaa0-v3; this is
a data-format identity, not an executable name.
The extracted groups-per-loop values are computed from these
boundaries and group lengths. The 54 listed operand/literal
words are initial listing data, not a complete runtime snapshot.
Runtime AC initialization, evolving operands, cache activity,
interrupt handling and precise timer accounting still require
reproduction before the measurements can calibrate a model.

The DEC documentation claims measurement accuracy within 5 ns
for this diagnostic. This is not a guarantee of universal
instruction latency or of emulator timing accuracy. The hardware
report does not establish all original switch settings; retain
this uncertainty. The existing DFMP case 55 discrepancy is
not resolved by recovering the diagnostic source.

## Microcode extraction

The listing decoder reads assembled U and D records and
validates record widths, unique addresses, timing definitions and
512 dispatch entries. KS10 uses 108-bit listing control words
and 36-bit listing dispatch words; KL10 uses 84 and 24 bits.
These are listing field representations, not a claim about
physical ROM storage layout.

KS10 T field bits 69:71 and KL10 TIME bits 54:55 encode
two through five minimum clock ticks. Raw J, dispatch,
skip/condition and memory fields are also extracted. Raw
dispatch targets do not by themselves resolve the executed path.
Neither variable memory waits nor special clock conditions are
included in these minimum tick counts.

| Listing | Control words | 2T | 3T | 4T | 5T |
| --- | ---: | ---: | ---: | ---: | ---: |
| KS10 V117 | 2010 | 1479 | 500 | 29 | 2 |
| KS10 V130 | 2024 | 1482 | 506 | 29 | 7 |
| KL10 V357 | 1972 | 1111 | 689 | 111 | 61 |
| KL10 V442 | 2048 | 1083 | 799 | 105 | 61 |

The histograms count assembled control words, not instruction
execution frequencies. No unpopulated words are invented.
A microcode interpreter or validated execution-path observer
is still needed to derive complete instruction costs.

## Verification and provenance

Registered testkit test tools/test-p10perf-source.py passes
with synthetic listings and with the recovered originals
(--source-dir). It verifies decoded fields, link/correction
handling, malformed input rejection, four control-word
histograms and all 123 DSKFA case labels against the installed
reference interface. The current source test passes with the
recovered listings; tools/test-p10perf-dskfa.py independently
checks all 250 complete loop layouts and correction arithmetic.
No shared installation or new hardware calibration is implied.

Local source evidence:
HOME/tmp/p10perf-microcode-v1.vyx6sxly

SHA256:
- dskfa.seq: 20f5ce64ac264cd3c5605fc1ac80953bb9e3c3cdba58a3f3f2f3b085e1641962
- ks117.html: 0db1d26e916a1a7f0e904353a46e1eed4197a565e3beeb33bc3b1c5993c3bc30
- KS10 V130 ks10.mcr: 9f4ebcf9f8087c233891fab75775e5b79c89dab65b1e0a9a1bf6f0c5e0d1d7b1
- KL10 V357 klx.mcr: 09c9bec7f4ae3200f1d899c90295808ce323ddd8897c00e6d8585d6155f676d1
- KL10 V442 klx.mcr: 75a89e855674f03071bc5789af275818c482c89ecef541aebeabbabcac57729e

Historical installed extractor (schema v1, before the corrections) SHA256:
747bdd2c6db7229ea60a4f8327960563432a2f2cfc2c878d1ae1b9c95fccf423

No guest/emulator core or timing profile implementation changed.
The reference-cost comparison prohibition for KS10/KL10 remains.
