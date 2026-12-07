# DAS V19 shared key and stage-private closure

2026-12-06. Native staged implementation only. The only
memmove caller is legacy strip_brackets; exclude native
memmove from staged builds. Emit literal_operator has no
caller, and its membership wrapper likewise has no other
native emit caller. Keep the routines in required stages.
No linker section surgery.

Use a shared exact five-bit right-aligned mnemonic key.
The native directive table is sorted by the same numeric
key. Preserve the accepted six-letter abbreviations SECTIO
and WARNIN and seven-letter SECTION, WARNING, P2ALIGN.
Alias digit codes remain distinct; ordinary directive keys
contain letters only. Parse the instruction mnemonic once
and reuse that key for ordinary opcode, fixed-AC alias, I/O
and HALT dispatch. Host/legacy code and formats unchanged.

| Words | V18 | V19 |
| --- | ---: | ---: |
| Resident image | 2067 | 2067 |
| BSS incl window | 10755 | 10579 |
| Window | 10224 | 10048 |
| Protected tail | 273 | 273 |
| Layout | 9948 | 9770 |
| Cold | 9887 | 9709 |
| Emit | 9960 | 9678 |
| Bundle | 40354 | 39521 |
| Stack | 1024 | 1024 |
| Logical extent incl origin 16 | 13862 | 13686 |
| User VM | 14336 | 14336 |
| Direct peak incl U-area 328 | 14664 | 14664 |

Layout plus protected tail 10043; five words spare.
176 logical words saved, no further allocation step yet.
374 words to 13312 logical with unchanged stack.

## Qualification

161784 original/candidate C classifier and key comparisons
pass. SIMH/D6FS 112/112: regression 21, opcode 4, stress 63,
lexer 4, startup 10, strict policy 10. Exact matched pairs
and kernel maps verified. Strict policy tests independently
encode base/kernel images, reject nonbase ADJSP and PORTAL,
noncanonical XCT/IBP and forbidden I/O, and check cleanup.
Twelve observed V19 exits (regression ten, opcode two),
VM 14336, direct peak 14664, bad=0, max stack 727.
Startup and stress functional only, not additional peak proofs.

| Workload | V18 user instructions | V19 user instructions |
| --- | ---: | ---: |
| Standard ten assemblies | 35553650 | 35008048 |
| Opcode DXR/DOBJ pair | 32033619 | 31531252 |

Instruction counts, not elapsed time. Host binary unchanged.
Final native pair equals the qualified candidate, including
the build with corrected KCC TLZ emission. Strict 14K gate
retained. No kernel/ABI changes, commit or installation.

Evidence: /home/theseus/tmp/das-key-share-20261206-v1.Mw15N8
reference-v18, candidate-v1/v2/v3, build-v1/v2/v3,
candidate-v4/build-v4, classifier-v1, policy-fixtures-v1,
regression-v19, opcode-v19, stress-v19, lexer-v19,
startup-v19, policy-v19, build-fixed-kcc-v1, final-native-v19.
Testkit: tests/validation/das-key-share-20261206-v1.

SHA256:
das.c: 91d53e2fbecb1b3a4dff0bea929fb6233700751915d8fe61a6a6cea41076d39b
das_native_runtime.h: 7106850d77f1552739d1f81dd4d4a1c2295d38738666622702202a5f55b72dea
Makefile: c81f40efd0fe92d61c0c28f62fed4a98d9c9f7fdd70516228a38120bba90b752
/home/theseus/tmp/das-key-share-20261206-v1.Mw15N8/final-native-v19/das.dxr: 308bda7453418299d4b53c5a7183a85bab20dad9278174cab61e099112b09443
/home/theseus/tmp/das-key-share-20261206-v1.Mw15N8/final-native-v19/DOVL02: 1cfd0b64c816e0784e9f07eb2393971abe4169699b151debd2f2112d83161fd6
