# PDP-6 GCC instruction form audit v1

Date: 2026-12-03. Testkit commit d6066ed5.
Reviewed GCC commit 3818a4bd with the existing native subtraction
working-tree changes in pdp10.h and pdp10.md.

## Scope and gate

GCC is the sole compiler price consumer. The new
tools/audit-pdp6-gcc-price-forms-v1.py checks the lexical inventory
against source hashes and the reviewed exclusions in
manifests/PDP6-GCC-REACHABILITY-20261203-V1.json. The scope is ordinary
local pdp10-dec-none native PDP-6 and portable-base compilation,
excluding arbitrary inline assembly. The review ledger is tied to
the inspected source snapshot, including the dirty subtraction
changes. A changed source hash requires a new review.

The 17 previously unsampled lexical candidates are later-CPU or
disabled patterns: ADJSP, DADD, DDIV, DFAD, DFDV, DFMP, DFSB, DMOVE,
DMOVEM, DMOVN, DMOVNM, DMUL, DSUB, EXTEND, FIX, FLTR and JFFO.
The ledger records the relevant pattern and C-output guards,
including the conditional registration of JFFO builtins and the
XKL2-only byte output paths. Two more mnemonic exclusions are
necessary despite existing numeric opcode samples: ADJBP shares
133 with IBP, and XMOVEI shares 415 with an older logical operation.
The audit rejects an observed excluded mnemonic even when the
underlying numeric opcode has samples.

HALT is separately classified. The HALT-only double arithmetic
stubs in libgcc1.s are not selected by t-none, which instead lists
the software D-format C sources. abort.asm does contain an explicit
HALT. A terminal instruction has no following IT0 fetch, so ordinary
interval timing is not evidence for this case.

The five generated spellings AOJL, SKIPG, SOSE, TDNE and TRNA
are absent from the GCC lexical subset but present in the combined
GCC/KCC inventory. Include these observed names in the required
matrix and retain dynamic mnemonic review as an open item.

## New direct timing samples

The two new probes reuse the existing Type 166 AAP pulse observer,
core-code and Type 162 fast-AC fixture. The independent oracles
check destination words, preserved data and next PC. The four
outer address configurations are direct, unit-indexed, one core
indirect word and unit-indexed core-indirect. No arbitrary index
value, multilevel indirect chain or complete flag oracle is implied.

* LOGIC-ADDRESS: 6016 rows, 192 opcodes, 1280 fixed sample classes.
  Boolean and halfword paths use five deterministic word patterns;
  the logical-test paths use four accumulator patterns. Both
  ordinary result modes and skip behavior are checked.
* WORD-ADDRESS: 3600 rows, 81 opcodes. MOVE variants and EXCH use
  six deterministic word patterns. Conditional operations use
  signed inputs -2 through +2; SKIP/AOS/SOS include AC0 no-result
  cases as well as AC1 destinations.

The parameter low two bits encode the outer addressing configuration.
For WORD-ADDRESS SKIP/AOS/SOS the remaining key is twice the
input index plus the AC number (0 or 1). The other cases use
the pattern index. All rows have positive measured ticks and
unique keys within each manifest.

Both registered shell regressions replay exactly against their
checked-in versioned TSVs:

* PDP6-PRICE-LOGIC-ADDRESS-20261203-V1.tsv
  SHA256 d6066995c6c6f8c36daf202dd76a3e917a812f186979d210bd1c4474c44ad532
* PDP6-PRICE-WORD-ADDRESS-20261203-V1.tsv
  SHA256 04b44c854d4a48b455d05cb2496c32302211c4bfc5b6c1c225eba83ee369b7ae

Total direct samples across the retained manifests: 166558.
These are nominal IT0-to-IT0 ticks, not physical calibration.

## Audit result

| Item | Count |
| --- | ---: |
| GCC lexical candidates | 236 |
| Named exclusions | 19 |
| Terminal mnemonic cases | 1 |
| Additional observed dynamic spellings | 5 |
| Eligible candidate names | 221 |
| Distinct eligible numeric opcodes | 220 |
| Eligible names without opcode samples | 0 |
| Ordinary fixed-address sample classes | 1324 |
| Ordinary fixed-address classes with samples | 1324 |
| Special mnemonic cases pending separate domain review | 32 |

The ordinary matrix is a conservative envelope of word operands
and fixed address classes, not an exact source-reachability proof.
Its sample counts, observed extrema and manifest provenance are
retained in PDP6-GCC-ORDINARY-FORMS-20261203-V1.tsv. Do not treat
sample maxima as certified execution bounds or a complete compiler
price table.

The report-only audit succeeds for the reviewed snapshot. Normal
strict invocation returns 1 (deployment not ready). Negative
tests with a stale source hash and an injected excluded ADJBP
mnemonic return 2 without producing a result file. Script ownership
audit reports 669 scripts, zero issues.

Evidence: HOME/tmp/pdp6-price-gate-v1.PZgM1Jzg.
Source inventory: HOME/tmp/gcc-pdp6-price-v6.xvaumM3H/source-candidates-v6.json.

## Remaining gate conditions

Review the 32 special mnemonic cases, including byte pointer sizes
and positions, shift counts, control transfer outcomes, stack and
BLT domains and AC-specific encodings. Resolve arbitrary address
and arithmetic operand timing, dynamic mnemonic generation and
assembler rewrites, actual linked runtime object reachability and
supported target options. Complete static formulas and verify the
GCC cost consumers. The reviewed source hashes and conservative
ordinary matrix are prerequisites, not a proof of source completeness.

No GCC price changes or installation in this milestone. No KCC or
production emulator modification. KA10 remains deferred until the
PDP-6 deployment gate passes.
