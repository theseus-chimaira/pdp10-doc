# Reusable SIXMD help library V75

MAN and HELP now use libhelp-v1.darc, with a shared C streaming
SIXMD topic selector and 71-word native 9-bit byte-pointer renderer.
Separate archive members; zero extra DATA/BSS in renderer. Exact output,
short/full topic selection, escapes, failure and EOF cases exercised
with actual S6REC scanner and mocked I/O on GCC/KCC, SIMH/AAP: all PASS.

| Stored image words | GCC old | GCC V75 | KCC old | KCC V75 |
|---|---:|---:|---:|---:|
| HELP | 2238 | 1998 | 2689 | 2483 |
| MAN | 2030 | 1899 | 2420 | 2370 |

APROPOS unchanged. HELP/MAN/APROPOS are external commands, so no DSH
minimal-resident saving. V76 optionally removes 165 further words from
all six links (whole unused syscall modules). No full booted-system
manual regression, native timing measurement, installation or commit.
Testkit tests/validation/daimos-libhelp-20261207-v75.c/.sh.
Evidence HOME/tmp/dsh-libraries-v75.HfPMR0, libhelp-tests-v75.QZ9Is2.
