# DSH resident literal pooling audit (V47)

This dated report records its own revision and test scope, not the current
DSH status. Current state: DSH.MD. Open implementation work: DAIMOS TODO_USERSPACE.MD.

## Scope and result

The accepted V46 chained minimal build uses 12454 initial words.
This experiment measures the incremental benefit of cross-object
literal pooling beyond the existing P10FOLD code-fold plan. The
production DOBJ1 format, assembler, linker and build remain unchanged.

Private source-matched DAS instrumentation reports the exact pool
boundary and each literal record from fill_literals. Reassembly of all
15 resident objects, including the selected syscall veneer source,
matches the original object bytes. The separately linked GCC archive
is not included in this audit. There are 113 scalar literal words,
87 without an outgoing relocation, of which 26 are duplicates.
The observed 292 incoming pool relocations are direct unindexed
references. Only whole unrelocated scalar literals with explicitly
read-only direct instruction references are selected; reject labels,
existing folded spans, indexed/indirect accesses, multiword spans,
outgoing relocations and non-instruction references. The corpus is
the retained V46 DSH build, not arbitrary assembler input. Pool entries
are behind an unconditional return or jump. This is not a general
proof of absence of address escape or computed aliasing in DOBJ1.

An independent survey of compiler-labelled 9-bit string candidates
finds 25 strings, 57 words, three identical words (DSH: SYNTAX) and
no additional word-aligned suffix. String folding is not attempted.

The experimental plan adds 26 one-word FOLD entries to the existing
resident plan. Installed DLINK accepts these exact equal scalar spans
and remaps the references. All three resident links and both verified
overlay pack/verify stages pass. No general linker invariant is relaxed.

| Component | V46 | V47 experimental |
|---|---:|---:|
| Chained minimal image (octal) | 021771 | 021737 |
| BSS (octal) | 004235 | 004235 |
| Initial words incl. stack/origin | 12454 | 12428 |
| Gap to 12288 | 166 | 140 |
| Rounded initial VM | 13312 | 13312 |

## Qualification and decision

The testkit audit recheck daimos-dsh-literal-audit-20261207-v47.py
reproduces the exact fold plan from the retained byte-matched object
and assembler traces; eight negative eligibility controls pass.
This is an experimental evidence checker, not a production optimizer.
The native test matrix uses the same V42 kernels and private simulator
as V46; the V47 shell is linked from the original V46 resident objects.
Minimal KCC system 120/120, minimal GCC system 120/120, observed wide
RUN 10/10, observed nested SOURCE 25/25: 275/275 candidate probes.
Separate matched V46 wide control 10/10. All five disks CLEAN,
orderly HALT, zero DCS stalls/drops. TX counts 27397 each full
minimal, 985 each wide, 1772 nested. No standard-profile V47 build.

Matched wide V46/V47 BRK 14088, VM peak 14336, SP max 12625.
V47 nested BRK 14040, VM 14336, SP max 13118 (same as V46).
Exact no-reload oracle passes three observed runs: parent 2828 words
and 29 READ, workers 2394 words and 23 READ, startup only. Two
workers per wide run, three in nested.

V46 remains the accepted build; V47 was not integrated because the
26-word saving does not cross an APR page boundary. DOBJ1 does not
carry sufficient general immutable-object provenance. No compiler
defect discovered, no install or commit.

Evidence: HOME/tmp/dsh-literal-audit-v47.cdBOSB, private DAS source
and binaries, objects/*.literals, labels, matching objects,
resident-v47.fold, rechecked-v47.fold, link-v47 and observer-v47.
Guest directories under HOME/tmp:

    edcore-dsh-live-v4-kcc-off.o4pJtP
    edcore-dsh-live-v4-gcc-off.ukoFA5
    edcore-dsh-live-v4-gcc-off.EDo9uk (V46 wide control)
    edcore-dsh-live-v4-gcc-off.iMhLwq (V47 wide)
    edcore-dsh-live-v4-gcc-off.mc91lH (V47 nested)

    V47 DXR    cbcbcbdf1ba77cf35eb5eeaca423a3707942da4fc4eb612be6be52e48f6c1e2c
    V47 bundle 4d794199a5f4a2754d0c3b60bfc71134e221c8708fb92288f53307239e609b75

## Implication for runtime target

The observed wide-run demand above the 13312-word rounded initial
extent is 776 words (including the 426-word interactive window).
Reaching the 12288-word *initial* goal alone would therefore yield
an estimated 13064-word BRK and a 13312-word runtime extent if the
other allocation demands remain identical. Without a layout or
allocation-model change, an 11264-word initial extent would suffice
for this observed workload to fit in 12288 runtime words. These are
arithmetic projections, not qualified high-water bounds.
