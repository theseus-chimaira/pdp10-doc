# GNU full-word symbolic integer initializers (v65h)

KCC b3b705c; testkit eb03e5f0. Builds on DAIMOS dff27f86
and DAS d7e24b5. See KCC-DOBJ3-WORD36-20261130-V65F-G.MD.

## Implementation

GNU GAS-mode static integer initialization accepts a direct static
symbol address converted to a word-sized integer followed by word-sized
constant addition/subtraction. The shared parser/generator recognizer
keeps the existing typed tree; KIR7 is unchanged. The generator
reuses static-pointer representation handling and computes the full
modular addend including the P/S byte-pointer bits. KPCODED v22 adds
a two-word payload (symbol identity, 36-bit addend) for the finalized
initializer. KOPT emits explicit %WORD36(anchor,addend) and advances
the existing layout cursor by one word. The unsigned octal output
is canonical across hosted/native transport sign extension.
No runtime constructor or new persistent AST field is needed.

This increment deliberately covers direct static symbol anchors;
general pointer expressions before the cast and narrowing/widening
integer conversions are not newly supported. Strict C89/C99
retain prior rejection. Runtime addresses and two-symbol addition
are rejected. Existing fixed-base DOBJ3 restrictions remain.

## Results

- Two fresh exact 44-cell replays: all passed, formerly compile_fail.
- 16 linked executions on PDP-6, KA10, KI10, KS10 across GNU89/GNU99
  and optimized/unoptimized; 80 independent linked-word comparisons
  against map addresses; 56 invalid-initializer rejections PASS.
- Extended 82-case integrated/split-phase suite PASS, including
  exact WORD36 transport in both modes.
- External void regression: 16 executions and 80 rejections PASS.
  Its obsolete WORD36 rejection is replaced by positive coverage.
- 72 static label-difference checks PASS.

Historical KCC remaining 440: 38 compile, 8 link, 260 policy,
133 runtime, 1 timeout. All 2008 unsupported cells unchanged.
No historical runtime-failure cohort replayed.

## Memory and installation

Native phases rebuilt with the installed integrated assembler/linker.

| Phase | Image | BSS | Total | Delta from v65b |
| --- | ---: | ---: | ---: | ---: |
| KCC/KCPP | 31503 | 3464 | 34967 | 15 |
| KPARSE | 57921 | 3301 | 61222 | 163 |
| KGEN | 60049 | 1391 | 61440 | 237 |
| KOPT | 24827 | 3785 | 28612 | 65 |

KGEN is exactly 60K static words. The 64K total-memory requirement
including live stack, heap, allocation overhead, buffers and OS
reservation remains unverified. No native image installed; the
existing native memory reductions remain intact.

Host KCC installed through local.tar.gz; prior binary backed up.
Archive SHA256:
e517b81d843bb07731376702e0b3e7c9292d5c51bdb2b8959ba85a615166d8e8
Installed host KCC SHA256:
30272b0bff5970a0d6aaf4cb9d2de03c0e88cdb00b153b6c34190c1aca1f92de

## Open runtime optimizer defect

The pre-change and candidate compilers both produce identical bad
optimized assembly for:

    extern unsigned long word;
    unsigned long f(void) { return (unsigned long)&word + 0777777UL; }
    unsigned long g(void) { return (unsigned long)&word - 0400000000000UL; }

MOVEI word+0777777 and MOVEI word-0400000000000 cannot implement
full-word arithmetic for arbitrary link placement. The unoptimized
path retains ADD/SUB. Investigate foldplus and related immediate
effective-address folds with a dedicated runtime/codegen regression.
The initializer test uses volatile raw addresses as its independent
runtime oracle and verifies actual linked words from the map.
No runtime fold fix is included in v65h.

Evidence: $TMPDIR/kcc-word36-v65h.DxvCkaCk/.
