# PDP-6 GCC Phase G absolute byte address and context evidence, V536

## Bounded context evidence

V525, V526 and V532 close the remaining 2338 direct result contexts
on V489, including BLT setup (108), EXTV (600), MOVDI (816),
extraction (568), native register operations (84), stack address
operations (42) and raw signed HI (120). BLT setup is not a new
full transfer test. MOVDI follows the existing dead-word, volatile
and overlap rules. Packed extraction follows the existing byte/word
address contract. Total 1240 new model outcomes, including 152
expected negatives, and 22744 positive checks; 11372 watched
intervals and 11968 data requests.

V535 joins all 4432 executable contexts to direct result evidence;
4306 have watched ordered data requests. The V536 no-data-core
policy report checks the other 126 exact sequences against their
register and immediate-address operands: 84 register contexts and
42 stack address contexts. These do not access data core in the
specified fast-accumulator execution domain. Instruction fetch,
literal-pool fetch and scratch accesses are not claimed as new
ordered data traces. 672 elision and 80 reject contexts retain
their existing dispositions.

V530 initially used a typed C 16-bit sign expectation for raw
HImode storage. That expectation is invalid for the right-justified
16-bit quantity in an 18-bit machine mode. The failed run is
retained. V532 uses the machine-mode contract; typed C exact16
sign extension is tested separately.

## Numeric byte pointer repair

V527 exposes invalid assembly (TOOBIG) for numeric encoded local
byte pointers in C exact16 loads. The MEM address retains the
complete 36-bit P/S/I/X/Y word, but the printer had selected the
18-bit word-address path. The HImode S=1 bitstream path also failed
to recognize absolute numeric constants.

The target backend now recognizes valid local absolute byte
addresses in byte-address context, emits the full pointer literal,
and handles numeric non-indexed, non-indirect S=1 HImode addresses
using the existing bitstream path. Native HI load/store selection
and length handling agree. Ordinary integer constants are not
reclassified globally. Extended/global pointer handling is not
changed by this local repair.

V529 reproduces the assembly failure in all 16 V489 profiles.
Private V528 and independent clean V531 each pass 32 model runs,
1920 vectors each, covering five native/logical geometries, signed
and unsigned exact16, volatility, stores and guard preservation.
The postinstallation V529 run on V531 also passes all 32 model
runs and 1920 vectors.

V533/V534 independently preserve all 1386 frozen corpus target
objects against V489. The clean build retains the 11 generated
instruction files and all 44 non-host deployment files. Only cc1
is replaced in the installed prefix; the remaining 47 deployment
files and 13 GCC-related tool identities match. KCC remains outside
this audit.

## Promotion and acceptance

Source commit 091065d48fae6c773199700be97c06ddfcd8a836 is on remote
master. Installed cc1 SHA256:
5d87b5750f9d5bbb2a8d95ba7e2a3c6d22b506480d608615a8318c7239d8ca7f.
Manifest:
PDP6-GCC-PHASE-G-ABSOLUTE-BYTE-CONTEXT-20261209-V536.json
SHA256 0f5100d3d709e58312a183c1fedc3d90488efb2ad8eb02b161213c2ea9738493.

The V489 context and producer evidence is not silently relabelled
V531. Rebind the affected source, printer and producer identities
to the installed compiler; retain identical model outcomes where
the existing evidence permits. Finish the applicable context cost
and EA policies, and G6 omission/staleness controls and G7 release
acceptance. All 508 obligations remain explicit; this checkpoint
does not claim complete Phase G or KA10 readiness. No new full
PDP-6 guest sweep.
