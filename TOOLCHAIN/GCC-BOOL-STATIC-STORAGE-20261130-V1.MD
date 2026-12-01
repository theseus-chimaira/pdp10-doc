# GCC standalone Boolean static storage (v1)

Status: verified and installed, 2026-11-30.

## Root cause and correction

All 44 GCC profiles of the unchanged bool-semantics.c fixture
returned exit 3 before correction. The C frontend correctly
normalizes nonzero constants to one, and _Bool has one value bit
and one 9-bit addressable storage unit. The target's standalone
narrow scalar convention right-justifies the storage unit in a
word. Arrays and record members instead follow their aggregate
packing rules.

In gcc/config/pdp10/pdp10.c, pdp10_asm_declare_object_name
previously selected INTEGER_TYPE only for scalar padding. Thus
the initializer of static _Bool sb5 = 5 emitted 001000000000
(octal), while the scalar load selected the rightmost byte.
Recognize BOOLEAN_TYPE in the same standalone VAR_DECL path,
using the Boolean machine mode's storage width instead of its
one-bit precision. Preserve the integer-type path exactly.
The initializer now emits 000000000001. No change to Boolean
conversion, aggregate packing, calling convention or libc.

## Acceptance

- Original bool-semantics.c: 0/44 before; 44/44 staged; 44/44
  installed. The original source and all 24 test checkpoints
  are unchanged. Each original assembly pair differs only in
  the sb5 initializer word, not any instruction or allocation.
- New GCC-only gcc-bool-static-storage-v1.c: 0/44 before;
  44/44 staged and installed. Includes volatile nonzero and
  zero scalar initialization, negative, real and pointer
  conversions, direct and indirect reads, local static storage,
  packed Boolean arrays and ordinary char/short storage guards.
- Existing six guard sources: 176 runtime passes and 72
  compile-only successes on both versions. All 248 assembly
  files are byte-identical. Three baseline compile timeouts
  under concurrent host load passed individually on retry;
  original timeout evidence retained. No new guard failure.

No additional target RAM, instructions or runtime dependencies
in the verified original fixture. The only installed change is
cc1, SHA256:
94d31868c3a2c5a8880e0a5556f570a185ead14f875baceb80d6aaf28ccd87f5.
The previous binary and build logs are retained. The host GCC
build still emits its existing old-source warning classes.

Evidence: $HOME/tmp/gcc-bool-v1.tmFOEZCj/.
Testkit manifests:

- PDP10-GCC-BOOL-REPLAY-20261130-v1.tsv
- PDP10-GCC-RUNTIME-CLASSIFIED-20261130-v5.tsv

B01 is closed. Historical remaining: 1513 cells across 45
sources. No KCC replay, DAIMOS changes, or full-matrix sweep.
