# GCC PDP-6 G3c3a: imported absolute WORD36 constants (v154)

## Correctness

The previous host and resident linkers routed imported absolute WORD36
anchors through address validation. This rejected valid full-width
constants, even though DOBJ3 supports anchor plus addend modulo 2**36.
The repaired paths use the full absolute symbol value. The host adds
the halves with carry; native DLINK uses target-word arithmetic.
Absolute values require no load-time relocation. RH18/LH18 and entry
address checks remain unchanged. Symbol maps preserve all 36 bits of
wide absolute values. Relative WORD36 requires a fixed nonzero base;
DXR and MRES cannot propagate a carry between halves.

Host -A remains an address-only import map; the defined-symbol map
can contain wide constants. No new object format, linker option or
compiler feature. DOBJ3 folding
and extended P10X1 links remain explicitly unsupported.

## Qualification

- 224 host DXR cases, 14 MRES cases, 136 old incorrect results and four
  invalid address/relative controls; all candidate cases pass. Seven
  anchor values, eight addends, four bases, object/archive provider,
  map/no-map and plain/folded assembler modes. MRES bitmap checked.
- 32 independent AAP/SIMH guest result comparisons pass.
- Resident linker source compiled with KCC, optimized and unoptimized,
  executed on PDP-6 with an independent file API harness. 112 positive
  cases and 20 negative cases pass; 64 old failures reproduced. Ordinary
  and short-read modes, full images and maps checked. This is not a
  booted DAIMOS execution of the installed executable. The harness
  required the current libc allocator and versioned memset implementation;
  initial incomplete link attempts were corrected before qualification.
- 378 LH18 cells pass, including the 72 required rejection cases;
  six guest comparisons and existing MRES companion checks pass.
  Historical LH18 fixtures retain their original assembler identity.
- DOBJ1/DOBJ2/DOBJ3, DAS WORD36, DOBJ/DARC/DLINK integration and
  relocated driver suites pass.
- Both BASE and PDP-6 optional archive suites pass 40 positive and 20
  negative configurations each. Independent reconstruction matches
  the new linked images and maps; actual PDP-6 execution passes.
  All 20 shipped archive hashes unchanged. 72 freshly compiled GCC
  objects byte-identical; 201 earlier linker fixture object hashes
  retained from v153 because the assembler is unchanged.
- 1398 previous dot/forward-assignment linked images reconstructed
  independently and byte-identical with v154. Two canonical rebases
  match and bind the actual driver, sources and tools. An earlier
  ledger comparison differed only in manual formatting; the final
  manual was validated and both canonical replays match.

Host DLINK rebuilt privately from source. Native executable
rebuilt independently and validated: 6760 image words, 2803 BSS,
10587 process words including the assumed 1024-word stack. Image
delta +29 words from v149/v153. No stack high-water or cycle claim.
DAS remains v153; size work deferred.

## Status

G3c3a closed in the bounded WORD36 absolute-constant scope.
Remaining G3c3: fold-plan remapping, relocation producer/consumer
inventory and ordinary/optional linker output modes. G4-G7 open.
No production installation, commit, physical hardware qualification or
booted native guest acceptance. source_complete=false,
deployment_ready=false.

Evidence: HOME/tmp/gcc-task-g3-word36-v154.ZNRxwLRT.
Canonical ledger: PDP6-GCC-DLINK-WORD36-ABSOLUTE-REBASE-20261205-V154.json.
SHA256: 102baf8843a8b3d801c2dc38be8a65cfac59d6c9d5c2976c7dc0c2c643258ed2.
