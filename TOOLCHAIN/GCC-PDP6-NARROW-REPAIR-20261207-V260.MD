# PDP-6 GCC narrow conversion repairs, v260

Date: 2026-12-07. Phase G, private compiler candidate only.

## Defects and repairs

The original v258 compiler aborts on a simple conversion from a signed
short memory object to unsigned char. The invalid RTL is a 9-bit
ZERO_EXTRACT from MEM:HI with an offset of 9. The low part of a logical
narrow memory object must not be interpreted as a field in a physical
36-bit memory word. In emit-rtl.c, gen_lowpart now loads the original
narrow mode before selecting the register low part. This also preserves
the memory access mode and volatility.

The first repaired compiler exposed a wrong result in widening a
signed size(6) object to unsigned char: 040 must become 0740, not 040.
The same-container-mode early return in expand_expr had bypassed
logical precision extension. expr.c now applies the existing exact
integer extension helper to integral widening within QI or HI,
according to the source precision and signedness, before converting
the result to the destination mode.

An indirect HI-to-QI conversion still failed after these fixes.
simplify_subreg incorrectly replaced MEM:HI with MEM:SI and a physical
word extraction, losing the byte pointer selector. Reject that
transformation for subword MEM. A subsequent diagnostic build still
failed: make_extraction changed HI to QI at the same pointer without
adjusting the selector. combine.c now refuses partial or spanning
extractions from subword MEM, preserving the original access and
performing the value extraction separately. Whole-value extensions
remain available. This conservative legality rule may also reject
some safe transformations; no optimized pointer-load replacement
is claimed. The existing dynamic loadhi sequence can require stack
space and substantial code. Its RAM and timing costs remain open.

## Bounded evidence

- Four original compile-time failures reproduced (-O0, base/pdp6,
  71/72-bit integer ABI); all four repaired compilations pass.
- Direct conversion, scalar widening and packed-neighbor matrix:
  all 16 configurations on both AAP and SIMH pass.
- Indirect signed/unsigned halfword loads, volatile sources,
  nested narrow casts and stack-local matrix: all 16 configurations
  on both models pass.
- Previous v258 scalar precision regression: all 16 configurations
  on both models pass.
- Intermediate builds retain 80 wrong-result model outcomes:
  32 for the same-mode widening defect, 24 each for the two
  incorrect indirect extraction transformations. There are also
  80 successful diagnostic outcomes. These are not new final passes.
- Unsupported size(10/12/17) attributes were removed from the initial
  fixture, not counted as compiler defects.
- Recompile the same 924 natural C cells: 912 byte-identical
  assemblies; 12 changed, all in packed-record-byte-position-v48d.
  Reassemble, independently reconstruct and execute those 12
  images on both models: 24 successful outcomes.
- The changed root objects have TEXT sizes 629 -> 630 (-O0),
  371 -> 369 (-O2), 371 -> 372 (-Os), four configurations each.
  DATA remains zero, BSS nine words. Not a linked-image or peak-RAM
  measurement.
- Total final-candidate guest outcomes: 120. Generated compiler
  files and complete MD inventory (563 codes, 64 profiles) unchanged
  apart from the new compiler identity. Archives retained, not rebuilt.

Two final audits are byte-identical. The repairs modify generic GCC
producer and combination code, so previous current-compiler evidence
must be rebound even though MD identities are unchanged. Historical
coverage: 379 nonempty static witnesses, 86/283 reviewed semantic
groups. Current bindings: zero pending full rebind. Still unreviewed:
197 groups / 199 paths, 121 dynamic and 104 lowering roots. No new
semantic group closure. MOVHI recognizer priority remains unresolved;
no additional natural failure demonstrated for code 425.
Timing, live DAS/KCC, G6/G7 and deployment remain open.
No installation or commit.

Final manifest: PDP6-GCC-NARROW-REPAIR-FINAL-20261207-V260.json.
SHA256: fa48be6caec9792cd0c385b646be8e76c80c53571bae16d51327ade7c6a46055.
Compiler SHA256: 05c90a3705e0bdbd63c1807b64fb9b0f06f4f0a4e0733fd4345a03333b971009.
