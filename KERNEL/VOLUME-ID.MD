# Common 36-bit volume identity

## Representation

A volume ID is one unsigned 36-bit word. Its unscrambled value packs
30 bits of four-second UTC slots since 2000-01-01 00:00:00 (bits 35:6)
and a policy-assigned six-bit system identifier (bits 5:0).
Slot = floor(seconds since epoch / 4), using ordinary Gregorian calendar
seconds (no separate leap-second encoding). The last slot starts
2136-02-07 06:28:12 UTC and includes 06:28:15. No wraparound is admitted.
The current native TIME36 clock supports 2026..2125; no clock ABI change.
Zero is reserved. The namespace contains 2^36 - 1 usable identities.

The stored identity is the fixed bijection x ^= x >> 17, multiply by
0325471563215 modulo 2^36, x ^= x >> 13, rotate left 11 within 36 bits.
This preserves uniqueness of distinct inputs and preserves zero. It is
not encryption, authentication or a hash. No random source is required.

## Policy contract

Policy assigns distinct site numbers (0..63) to independent host and
native systems. At most one ID may be issued per site in any four-second
UTC slot. The clock must be valid; after clock rollback or snapshot
restoration, policy must prevent reuse of previous (slot, site) pairs.
If that cannot be assured, do not issue an ID under that site. These
requirements apply across all filesystem formatters on a system.

The generator is deliberately stateless: identical input produces the
same ID. No collision checking, sequence counter, issuer state file,
lock directory, waiting loop, entropy source or additional syscall.
Policy supplies the site number and admissible time. No persistent
volume-ID allocator or automatic runtime enforcement is introduced.
The previous persistent issuer experiment is retired, not a supported
alternative. Its sources, archive member and dedicated tests were removed.

## Human representation

Alphabet: 23456789ABCDEFGHJKLMNPQRSTUVWXYZ. Each character represents
five bits. Append CRC-4 (polynomial x^4+x+1, initial zero, MSB first,
no final XOR) to the 36-bit stored identity and emit eight five-bit cells
in most-significant-first order, displayed XXXX-XXXX. The decoder also
accepts eight ungrouped uppercase characters. Forbidden characters, wrong
length, bad CRC and zero ID are rejected. CRC checks transcription only;
no extra checksum word is needed for display. Filesystem integrity fields
remain independent.

## Implementation

userland/libc/volume_id.h defines the interface. Three independent archive
members: volume_id.c (volume_id_generate(slot, site, &id)), volume_id_time.c
(volume_id_time and volume_id_clock), and volume_id_text.c (encode/decode).
Invalid arguments fail without publishing an ID. Calendar and packed UTC
conversion produce the same slot. Separate archive members avoid loading
unused code; no permanent DATA/BSS or KCORE storage.

The library is implemented and qualified. DTFS now requires the single
36-bit ID and five-word DTVOL record; see DECTAPE.MD. Host mkdtfs -s SITE
and native MKFS.DTFS -S SITE explicitly receive the policy-assigned
site. No automatic provisioning or persistent allocator. D6FS and TSFS
media/formatter migration and user-facing ID text display remain open.
No transitional DTFS media schema is supported.

## Qualification

2026-12-13: testkit tests/validation/volume-id.sh. Host C89 and all four
GCC/KCC x SIMH/AAP combinations PASS. Independent Gregorian/calendar
and polynomial-division reference: 27 calendar cases, 255 distinct
(slot, site) vectors, deterministic repeat, four-second boundaries,
century/leap dates, range/invalid input and reserved-zero rejection,
40 single-bit codeword errors, text length and forbidden symbols.
Standalone libc archive build PASS. KCC TEXT words: generator 57,
calendar 321, codec 323; DATA/BSS zero for all. Previous generator plus
calendar plus persistent native issuer were 552 TEXT words; now 378
(-174, excluding unchanged codec and syscall dependencies). No active
install/commit/push. No full guest filesystem migration qualification.
Evidence HOME/tmp/volume-id-stateless.IzbTrQLt and
HOME/tmp/volume-id-test.uCnjuDKS. Prior persistent issuer experiment
recorded in PROJECT-STATE.MD, superseded by this design.
