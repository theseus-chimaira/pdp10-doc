# P10PERF source and timing model organization

The p10perf analyzer reads measured or nominal timing reports.
Keep the distinction between PDP-6 pulse timing, KA10/KI10 nominal
manual-based estimates, KLH10 diagnostic-class estimates, and the
KS10 RTL execution model. Different model hashes and timing domains
are not interchangeable.

## Standalone assembly optimization ranking

For PDP-10 assembly skill work, first require correctness and the
specified ABI/CPU/side effects. Minimize actual linked RAM plus
simultaneously live stack and scratch; only at equal RAM rank matched
guest execution costs. A smaller routine may win this ranking despite
a timing regression; the existing compiler acceptance gates remain
unchanged. Report the regression rather than relaxing the gate.
Use "smallest tested" unless a lower bound or exhaustive search proves
minimality. See pdp10-testkit/refs/asm-minimal for the tested signed
power-of-two interval examples (2026-12-14): seven routine words
versus two five-word alternatives, equal extra stack, 75 inputs on
PDP-6 SIMH/AAP and KA10 SIMH. The TDZA variant wins equal-RAM
PDP-6 AAP timing (10770761 versus 11087040 full-driver logical
ticks). These model ticks do not establish physical-machine latency.

## Canonical commands and models

In daimos-tools, p10perf.py installs as p10perf. The active JS
adapter p10run-js.cjs loads p10perf-ka10.cjs or p10perf-ki10.cjs.
KA10 floating-point eligibility and costs are in
p10perf-ka10-float.cjs. These are the latest previously active
coverage models, not new timing rules.

The reference tables are in p10perf-reference/*.tsv and install
into share/daimos-tools/p10perf-reference. The current source
extractor p10perf-source.py installs as p10perf-source, including
the corrected cache-loop layout and byte-pointer listing decode.
p10perf-dskfa.py implements DSKFA loop construction and integer
correction rules; p10perf-ks10-seq.py replays observed DEC V117
and FPGA V130R1 sequencer inputs. These are not a physical timing
calibration or a substitute for guest execution.

The older narrow-domain JS models and intermediate RTL modules use
functional suffixes to keep distinct regression domains separate.
The obsolete cache-reversed and word-layout extractors and the
DEC-only sequencer have been removed from the current source tree.
Use the canonical corrected extraction and shared sequencer only.
Existing model schemas (including p10perf-dskfaa0-v3) and historical
source fingerprints are preserved. Files named by function do not
imply equivalent model hashes. Report comparisons still require
matching model identity and an explicitly matched workload.

See P10PERF-KS10-RTL-BATCH.MD for the canonical RTL build and the
separate experimental abort-admission model. Historical qualification
documents retain their original revision labels and evidence.

Detailed nominal timing and compiler price qualification:

- [KA10 dynamic timing](P10PERF-KA10-DYNAMIC.MD)
- [KI10 dynamic timing](P10PERF-KI10-DYNAMIC.MD)
- [GCC PDP-6 execution costs](P10PERF-GCC-PDP6-COST.MD)

The KA10/KI10, combined native-form and reference tests are registered
under unversioned names; see P10PERF-KA10-KI10-INTEGRATION.MD,
P10PERF-PROCESSOR-REFERENCES.MD and P10PERF-KL10-REFERENCES.MD.

The canonical PDP-6 profiling roots are aggregate, calibration, arithmetic
and stack; the KL10 reference observer is kl10-class-observer. See
P10PERF-PDP6.MD and P10PERF-KL10-REFERENCE-PROFILE.MD. The shared
backend fixture runner is test-p10run-backends.py.
