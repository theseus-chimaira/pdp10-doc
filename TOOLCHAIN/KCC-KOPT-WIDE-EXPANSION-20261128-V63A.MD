# KCC v63a: fixed-register wide expansion in KOPT

KCC 4130d4e (parent 4fccc7e); daimos-testkit d5abef1;
pdp10-testkit a5a8c7b9. Date 2026-11-28.

## Architecture

KGEN retains expression evaluation, allocation of all physical ACs,
spill selection, stack accounting and label numbering. KOPT expands
wide addition/subtraction and signed/unsigned relational comparisons
into exactly the same assembler text previously constructed in CCGEN2.
Both resident-register and stack-backed comparisons are supported.
No additional scratch registers, allocation state or expression tree
are needed in KOPT.

KPCODE4 preserves the v3 canonical target floating-point representation
and existing record layouts. New record 21 carries nine 36-bit words:
operation kind, flags, relation opcode, label sequence number, first
high and low ACs, second high and low ACs, and flag AC. Kind 1 is
add/sub (flag bit 0 selects subtraction; opcode and flag AC zero).
Kind 2 is comparison (bit 0 unsigned, bit 1 stack-backed).
KGEN flushes the existing peephole buffer before emitting the record,
just as it did before emitting the opaque assembly template. KOPT
validates record length and operands and uses the same fixed-register
expansion as the integrated compiler. No additional stream buffer.
KGEN and KOPT must be updated together; mixed v3/v4 streams fail.

CCGEN2-GEN is a phase-specific native object, in both hosted bootstrap
and native self-build inventories. The ordinary integrated compiler
uses the shared emitter. The old 1400/1600-character comparison buffers
are now 64 characters, and the 384-character add/sub buffer is gone.
Peak native stack consumption has not yet been measured.

The originally considered general late peephole relocation is deferred:
flushcode and foldtrna interact with KGEN's skip state, label
references, and ring overflow. Do not copy the full optimizer into
both stages or weaken code generation to move it.

## Measured static footprint

Fresh candidate host-built native bootstrap, compared with v62j
native-build-v62j evidence. DXR image plus BSS in decimal PDP-10 words.

| Phase | v62j | v63a | Delta |
| --- | ---: | ---: | ---: |
| KCC | 6268 | 6268 | 0 |
| KCPP | 30466 | 30466 | 0 |
| KPARSE | 65431 | 65431 | 0 |
| KGEN | 78948 | 78485 | -463 |
| KOPT | 22572 | 23008 | +436 |
| Total | 203685 | 203658 | -27 |

CCGEN2 text 26341 -> 25873 (data 3, BSS 6 unchanged).
CCKOPT text 1021 -> 1457 (data 0, BSS 2096 unchanged).
KGEN remains 12949 words over 64K even before heap, stack and OS.
KPARSE is still only 105 words under 64K.

## Validation

- Existing registered 40 optimized and 40 unoptimized phase identity
  suite passes, including exact target-FP and wide-string transport.
- Independent daimos-testkit regression builds actual native phase
  drivers as host executables. 38 baseline translation units plus
  the dedicated wide-expression fixture, each compiled in two modes:
  78/78 byte-identical KGEN/KOPT output pairs.
- 16/16 direct comparison record expansions match v62j raw-text
  replay, covering all four conditions and all four combinations of
  signedness and resident/stack operands. The source corpus did not
  produce stack-backed compare records; direct replay covers expansion
  only, not allocator selection of that path.
- Invalid operation, flags, register and flag-AC records, truncated
  record, and incompatible v3/v4 input rejected; existing format
  roundtrip regression passes.
- All five native DXRs cross-compile, assemble and link. No native
  guest execution or native self-build performed. Existing native
  bootstrap is not replaced; the candidate is staged only.

Evidence: HOME/tmp/kcc-kopt-v63a.O9NmDz (phase.log, wide-test.log,
native-rel.log, stage.log, native-rel/, local.tar.gz).
Independent phase evidence: HOME/tmp/kcc-kopt-wide-v63a.jus98jhz.
Candidate local.tar.gz SHA256:
e97675f609ea3aaf3df60f4036381ec91569c20817959b8105d804653c428ebd.

Next candidates: fixed-register wide shifts, multiplication/division
sequence expansion, then packed data and cross-word bitfield operations.
Prioritize compiler correctness and phase identity over speculative
redistribution; continue measuring linked image and stack separately.
