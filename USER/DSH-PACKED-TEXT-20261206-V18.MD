# DSH: packed text input and library profile (v18)

This dated report records its own revision and test scope, not the current
DSH status. Current state: DSH.MD. Open implementation work: DAIMOS TODO_USERSPACE.MD.

## Implementation

Script execution consumes S6REC payload directly into the existing
packed dsh_line record, rather than calling u_text_getline into a
181-character intermediate and repacking every character. SIXBIT
payload length is returned by u_text_getpacked. The shared reader
validates record type and length, handles partial word transfers,
zero-pads unused words and propagates EOF/errors. u_text_gets6 now
uses the same reader and adds its counted header after successful
read. Valid records preserve the previous character stream. On an
oversized record the packed reader discards the payload as the
existing counted reader did; the old DSH character reader returned
before discarding it. DSH stops executing the file on either error.
This may cost additional reads for malformed or oversized input;
normal script execution adds no file or overlay access.

The DSH build selects U_LIBC_PACKED_ONLY for its own libc/u.c and
libc/text.c objects. This omits C-string SIXBIT equality/packing,
path-based character reader opening, character getline and the
configuration field/key parsers. The native packed input, output,
counted reader and required syscall interfaces remain. Neither
profile drops any shell grammar or capacity. Other programs retain
the full default libc interface. This is an explicit reusable
library profile, not a bypass for a compiler or linker defect.

## Matched GCC v236 build measurements

| Profile | DXR image octal | BSS octal | Initial logical words |
|---|---:|---:|---:|
| v17 minimal monolithic | 026637 | 001002 | 13233 |
| v18 minimal monolithic | 025442 | 001002 | 12596 |
| v17 minimal overlay | 022664 | 005303 | 13447 |
| v18 minimal overlay | 021467 | 005303 | 12810 |
| v18 standard, all interactive features | 030202 | 001023 | 13989 |

All profiles save 637 image words. BSS is unchanged. The native
script reader frame falls from 0155 octal (109) to 072 (58) words.
The 1024-word stack reserve is unchanged. Parser 2230 words,
startup 380, window 2240 and bundle 2622 are unchanged; packer
verification passes. Rounded initial overlay extent 14336 -> 13312,
PS sample 15360 -> 14336. Both save a full 1024-word APR page.
Initial 12K deficit 522 words before dynamic heap. No peak-memory,
physical-residency or instruction-speed claim.

The complete default text object grows from 01021 to 01033 octal
TEXT words (+10 decimal), because the shared packed reader adds
an entry and counted wrapper. Private static-entry and inline-core
experiments did not reduce that cost and were not adopted. Full
libc retains its existing interfaces. No claim that all other
programs have unchanged image sizes. DSHCOMP, INIT and LOGIN link
with the full library and pass DXR validation; their live behavior
was not requalified here.

## Verification

Host record fixture: each of full and packed libc tests all lengths
0..180 and transfer chunks 1..16 (2896 combinations per profile),
counted/direct data equality, padding, guards, oversized record,
truncation, read failure, wrong record type and invalid buffers.
Full library also checks character getline and configuration parsers.
PASS. Prior expansion, grammar, packed RUN, builtin, sparse state,
AST, positional, startup, history and fixed-limit tests PASS.
The existing host pipeline PID warning remains; no new compiler
fault identified. All target compilations use private GCC v236.

33/33 real-DCS v17 expansion/ownership probes PASS on the v18
shell, including script SOURCE/SHIFT and nested function behavior,
wide argv, alias/glob, substitution, PS and orderly HALT. D6FS CLEAN.
Diagnostic uses prebuilt 96K KCC kernel and accepted DAS V14 pair;
no new KCC compilation. Pipeline/root-I/O, full-GCC boot, complete
conformance, maximum stack/VM and DTFS/TSFS acceptance remain open.
In-place heap growth and bytecode evaluation not implemented in
this stage. No additional overlay transitions, production install,
kernel change or commit.

Tests in daimos-testkit:

    tests/host/daimos-dsh-packed-text.sh
    tests/validation/daimos-dsh-expand-live-20261206-v17.sh

Evidence under HOME/tmp:

    dsh-packed-lib-v18.joVH5f
    edcore-dsh-live-v4-kcc-off.BJaUmG

2026-12-14 test consolidation: The packed text fixture was renamed; both reader build profiles retain the same 2896 cases each.
