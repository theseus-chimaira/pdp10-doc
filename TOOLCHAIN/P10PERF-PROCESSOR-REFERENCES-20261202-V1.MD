# p10perf: historical processor references (2026-12-02)

## Implemented scope

daimos-tools p10perf-v4.py installs as bin/p10perf. The five
versioned ASCII TSV files live in share/daimos-tools/p10perf-reference-v1
(or next to the source executable in a checkout). The Makefile installs
and removes the reference files with the tool.

    p10perf reference --machine pdp6
    p10perf reference --machine ka10
    p10perf reference --machine ki10
    p10perf reference --machine kl10
    p10perf reference --machine ks10

The default, p10perf reference, retains the byte-identical historical
PDP-6 output. report, compare, memory-reference, and AAP V1/V2/V3
profile parsing remain unchanged. The new references are not dynamic
timing models. No guest or emulator timing code is modified.

| Machine | Records | Meaning |
| --- | ---: | --- |
| PDP-6 | 23 | Instruction classes, fast and slow configurations |
| KA10 | 110 | Execution components, corrections, selected 1968 complete instruction figures in two operating modes |
| KI10 | 200 | Grouped instructions, ranges, modes, correction factors |
| KL10 | 9 | Representative published class timings |
| KS10 | 123 | DSKFAA0 original DEC hardware diagnostic cases |

Record counts include groups, modes, and corrections, not just
distinct opcodes. Each newer table includes source and conditions
in comment headers. The legacy PDP-6 source and limitations remain
documented in P10PERF-PDP6-20261202-V1.MD.

## Sources and interpretation

KA10: DEC-10-HGAA-D (May 1968), chapter 2, especially pp. 2-11
through 2-30. Published exec/user numbers assume direct unindexed
addressing, instructions and E in the same 1 us core module, and fast
ACs when needed. Parenthesized timings include user relocation.
Multiplication averages are explicitly distinguished from fixed
instruction values. Source:
https://bitsavers.trailing-edge.com/pdf/dec/pdp10/KA10/DEC-10-HGAA-D_PDP-10_System_Reference_Manual_196805.pdf

The KA10 stage rows are from DEC AA-H391A-TK (June 1982), D-11
and D-13; they are not whole instruction costs. D-11 gives corrections
to the 1968 figures, not a second independent instruction table.
The full address/memory/fetch flowchart remains to be transcribed
and implemented.

KI10: AA-H391A-TK, D-5--D-7. The table excludes the overlapped
0.89 us instruction fetch. It assumes ME10/MF10 1 us core, direct
unindexed addressing and no conflicts between memory accesses; DFN
and UFA assume E=A+1. Ranges, exceptional outcomes, and additions
for indexing, indirect cycles and paging remain separate. The
D-8--D-10 timing charts are not yet executable models.
https://bitsavers.trailing-edge.com/pdf/dec/pdp10/TOPS10_softwareNotebooks/vol05/AA-H391A-TK_DECsystem-10_DECSYSTEM-20_Processor_Reference_Jun1982.pdf

KL10: Datapro 70C-384-01 (September 1978), p. 70C-384-01d.
The nine class figures cover 1080/1088/1090/1099 as a group and
do not establish KL10-A versus KL10-B, cache hit state, or
instruction overlap.
https://bitsavers.computerhistory.org/pdf/datapro/datapro_reports_70s-90s/DEC/70C-384-01_7809_DECsystem-10.pdf

The downloaded Computer History Museum collection containing
"Evaluation of a Processor's Performance by Modeling" includes
the KL10 model discussion but the thesis portion stops partway
through Appendix 2 (printed p. 74); the advertised Appendix 4
architecture/implementation tables were not found in that portion.
No stage table was inferred from corrupt or missing text.
https://archive.computerhistory.org/resources/access/text/2024/09/102739899-05-0010-acc.pdf

KS10: complete 123-case DSKFAA0 comparison, DEC hardware column.
Preserve diagnostic operation, normalized microseconds, printed
comparison-column value and disagreement status. Case 55 DFMP:
diagnostic text 63.350 us, comparison column 65.350 us.
Both remain visible; neither is accepted as a calibration oracle.
The FPGA results are not DEC measurements and were not imported.
Cache, memory and exact diagnostic execution conditions require
further investigation.
https://www.techtravels.org/KS10FPGA/DSKFA.pdf

## Verification and limitations

The 1968 and 1982 manuals and KS10 comparison were downloaded on
the development host and their extracted text inspected. Web PDF
screenshot requests failed; this is a text transcription, not a
complete independent visual audit. Some scanned tables have OCR
errors. Do not treat these reference rows as final calibration
oracles until validated against rendered originals and controlled
hardware/diagnostic fixtures.

Registered pdp10-testkit test tools/test-p10perf-reference-v1.py
passes for source and installed executable. The ownership audit
reports zero issues. The default reference output is byte-identical
to v3. Fourteen archived successful profile reports from
p10run-backend-regression-v1.bo0i_hwk produce identical JSON under
v3/v4. No broad guest correctness or physical timing sweep was run.

Evidence in HOME/tmp/p10perf-reference-v1.G7oWLg0P:
ka10-alt.pdf SHA256
f9c52fab0b6416906d6ed13d9d6239b6d7c5ef523c08d7a881cdc5329f149716
processor-alt.pdf SHA256
48362d1ce2f3ded67378a3fa661ebce8c7bd0fb14ac6c87a6a0baad8db66b7cc
dskfa.pdf SHA256
5581dc71644fa8132aa4aacc8c7446ac4e94560100b209761d1d30ff55213d64

Previous installed analyzer retained at
HOME/tmp/p10perf-v4-install.hC4aqFJ3/p10perf-v3.

Next: validate full KA10/KI10 stage and memory formulas; implement
processor-specific dynamic aggregation with explicit model IDs;
recover exact KS10 diagnostic fixtures and resolve case 55; obtain
KL10 instruction timing diagnostic records and model-specific
cache/overlap data. Do not assign arbitrary opcode weights, add
published averages across incompatible configurations, or present
modeled time as physical elapsed time.
