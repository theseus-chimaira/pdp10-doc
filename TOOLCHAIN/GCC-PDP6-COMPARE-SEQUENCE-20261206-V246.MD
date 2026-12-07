# PDP-6 GCC comparison and widening sequences (v246)

13 previously unwitnessed static alternatives, 255 actual printer
sequences per base/PDP6 71/72 profile. 1020 sequences, 3024 instruction
words and 60 local RH18 branch relocations. All four printer objects
identical. Execute 2295 fixtures per ABI in both AAP and SIMH, using
actual sequences, independent rational SF comparisons, integer
comparisons, normalized DF nonzero/sign and SF widening expectations.
Guard all ACs and two memory words, regular stack pointer preserved.
80 positive guests / 9180 sequence result checks; four negative guests
with deliberately incorrect expected value reject. All 42 images/maps,
fixture sources, encoded words and logs independently revalidated at
publication. Only two profile representatives executed because all
four printer objects match. No new timing, full RTL reachability or
arbitrary floating encoding proof. No compiler change.

Initial source binding rejected parallel libc/u.c edits; retained
content matches commit 6e55a3c3199a63c92da6d7293e225d0c5b30f94f.
GDB script newline escaping and list/tuple comparison corrected.
Live tool and libc changes not qualified. 325/377 nonempty alternatives
witnessed, 52 unwitnessed. All 283 semantic reviews, 121 dynamic and
104 lowering roots remain. No production installation or commit.

Registered test: tools/audit-gcc-pdp6-compare-sequence-v246.py.
Manifest: PDP6-GCC-COMPARE-SEQUENCE-FINAL-20261206-V246.json.
SHA256: af794737bb7a575f3c52137e0d86a9098f4d5ec5016f188e51f76ffe6edcac1c.
source_complete=false, deployment_ready=false.
