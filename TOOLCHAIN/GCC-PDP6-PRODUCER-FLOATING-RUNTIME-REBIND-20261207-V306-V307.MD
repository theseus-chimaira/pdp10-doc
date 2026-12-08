# GCC PDP-6 producer, floating and runtime word rebind v306-v307

The private v301 compiler and its archives are unchanged. Re-run all
924 historical natural producer observers, including 376 scalar
observers, against the exact v305 source and command grid. Check
GDB and observer identities and regenerate the current recognizer.
All 924 traces pass with unchanged plain assembly, derived/scalar
event multisets, split and late alternative records. Counts:
13628 derived events, 1404 scalar events, zero early split events,
317183 late alternative events. These are bounded observations
only, not general producer reachability.

23 source-site mappings: eight backend output sites move by
69 lines, two backend scalar sites stay fixed, and 13 generated
recognizer/peephole sites are reconciled. The first mapping attempt
required byte-identical extended peephole context and rejected
renumbered generated labels. Verify the precise +1 label renaming
in the two affected local blocks, preserve predicates and
generator calls. One recognizer condition retains its return code
90 and condition despite relocated generated labels. All current
per-cell counters match after the explicit mapping.

Recompile all 300 historical FP translation units (126 cells);
all assembly hashes match. The initial invocation used an
incorrectly transcribed frame directory, corrected in r2. Reassemble
426 actual roots, including startup; retain the exact historical
assembler instruction/data traces. Independently resolve current
archive selections and reconstruct image, map, entry and normalized
forms. All 126 images/maps/forms match; verify 252 historical
AAP/SIMH reports. No FP workload selects the changed divider.
No fresh guest runs and no change to the tested FP object sizes.

Map all 263 historical archive members by member order and exported
symbol set, with exact prior trace and current body comparisons.
108 offsets move. 261 bodies are identical; two native71 divider
bodies changed. Preprocess the corrected libgcc1.s with the v301
driver flags and trace the resulting object using the retained
v221 assembler. The object hash matches both new divider members.
Runtime normalized form population changes: four additional
603 AC1 immediate TLNE forms and four additional 661 AC2 immediate
TLO forms. Both normalized forms exist in the historical price
ledger; no newly introduced normalized runtime form. This does
not qualify the exact new operand/sequence timing or all runtime
execution contexts. First FP link audit completed its per-cell
work but failed final report serialization because a hash helper
expected Path; corrected and replayed all cells in r2.

Work HOME/tmp/gcc-pdp6-producer-rebind-v306.HLQgf3GL.
Manifest PDP6-GCC-PRODUCER-FLOATING-RUNTIME-REBIND-20261207-V307.json.
SHA256 389b561518d15298077a2a04bd81bb677c8d91a29f429d97727179423cc0dc8b.
Three manual audit entries registered. Existing 36 ownership issues
unchanged. No compiler change, installation, commit or KA10
integration. Remaining strict dynamic/static contexts, FP hooks,
runtime execution and affected form/cost/ordered request joins
before resuming the incomplete v300 coverage queue.
source_complete=false, deployment_ready=false.
