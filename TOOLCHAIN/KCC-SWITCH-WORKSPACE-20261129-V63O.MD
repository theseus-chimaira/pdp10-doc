# Native KCC v63o: bounded switch workspace and 36-bit dispatch

Compiler 4d6b7f3, parent 52bf10d; DAIMOS-testkit f88194e.
KPT7, KIR2 and KPCODEC are unchanged.

## Correctness

The previous dense-table strategy could select an inclusive range
larger than MAXCASE (513) while indexing a MAXCASE-entry temporary
array. A 200-case switch with values 0,3,...,597 reproduced a
segmentation fault in the hosted compiler in both optimization modes.

Case values were also stored in host int rather than target INT.
The extreme signed 36-bit case fixture compiled but returned failure
on PDP-6. Range subtraction and the qsort comparator could overflow.
Hashing the magnitude of the minimum signed word was unsafe.

The generator now stores case values as INT and normalizes hosted
values to signed 36-bit words, matching the machine CAM/CAI ordering.
The native normalization is an identity. The range test uses unsigned
subtraction and tests the span before adding one. Dense ranges ending
at the maximum signed word use an inclusive upper-bound comparison.
Indexed table displacements use the signed low 18 bits.

Dense tables are emitted directly from a sorted case vector.
Power-of-two hashing uses the selector's low bits; other hashes
take the magnitude of the signed remainder, not of the selector.
The same formulas populate the compact slot map in the compiler.
The four dispatch strategies remain linear, dense, hash and split.

## Temporary memory

Count cases without modifying the tree, allocate exactly two native
words per actual case (minimum one entry), then collect labels with
the existing label folding. Release the vector before generating
the statement body, so nested switches do not retain enclosing case
vectors. The shared hash map has 128 byte entries (32 native words).

Native gswitch stack allocation was 04010 octal (2056 words); now
045 octal (37 words). Saved registers, called functions, allocator
metadata and the dynamic case vector are additional. A maximum-size
513-case vector occupies 1026 words before allocator overhead.
The two former fixed arrays occupied 2052 words even for a tiny
switch. Dense table output no longer allocates storage proportional
to the numeric range. The counting pass and sorting are a compile-time
tradeoff; actual compilation speed and peak process RAM remain unmeasured.

## Static native DXR image plus BSS (36-bit words)

| Phase | v63n | v63o | Delta |
| --- | ---: | ---: | ---: |
| KCC | 6300 | 6300 | 0 |
| KCPP | 32198 | 32207 | +9 |
| KPARSE | 64210 | 64216 | +6 |
| KGEN | 71778 | 71943 | +165 |
| KOPT | 29050 | 29051 | +1 |
| Total | 203536 | 203717 | +181 |

Static growth is accepted for correctness and lower temporary RAM.
KGEN still exceeds 65536 by 6407 words before dynamic memory.
Switch dispatch remains in KGEN: register allocation, label lifetime
and peephole interactions must be accounted for before moving it.
The next relocation should not duplicate the allocator in KOPT.

## Validation

- 44 switch compilation pairs, PDP-6/KI10, optimized/unoptimized.
- 22 candidate PDP-6 executions passed, including dense range 598,
  maximum 513 cases, signed extremes, dense ranges touching either
  extreme, unsigned selector, both hash variants and nested control.
- Baseline dense case fails; baseline signed-boundary guest returns 1.
- 76 compiler-source pairs have identical KPT and KIR streams;
  34 assembly identities and 42 changed outputs. All 42 changed
  assemblies assemble successfully with DAS.
- Integrated/split phase gate passed 80 cases on the preceding
  candidate before the native-only normalization simplification.
  Final compact differential and native links use the accepted source.
- All five native DXRs build and link. Three prior unused-code notes
  remain. Full native compiler guest execution remains outstanding.

Evidence: HOME/tmp/kcc-switch-v63o.zEntU8 (native-word.log, phase.log,
test.log, stage.log, local.tar.gz). Compact differential evidence:
HOME/tmp/kcc-switch-v63o.5a3_mk9a.
Archive SHA256:
7fc46892224920c0be8ebb8898f3eefd50801391f0bdf4226a5a916dd70d076e.

The archive is staged only. The installed bootstrap and DAIMOS
kernel source remain unchanged.
