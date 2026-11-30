# GCC v60w: double-word register moves and inherited reload groups

Compiler `86a30150`, testkit `7b1b350f`, parent v60v.

The original complex-2.c source failed fifteen registered cells.
Two independent defects were identified without changing the source.

On PDP-6 O0, an assembly diagnostic immediately after the call to f
observed AC1:AC4 = 576400000000,400000000000,202600000000,0
(octal), the correct -1.0 and +3.0 results. The caller copied the
imaginary pair AC3:AC4 to AC4:AC5 with MOVE 4,3 followed by MOVE 5,4.
This destroyed the original low word before reading it. The pre-KI10
DF move pattern now emits the low-word MOVE first for an upward
one-register overlap. Downward moves and native DMOVE are unchanged.
The existing DI overlap handling remains unchanged. No added target
instructions or registers are required for these pair copies.

The KI10 O2 reload dump showed a different problem at insn 56.
A tied DF subtraction used reload 0 = AC4:AC5 (RELOAD_OTHER), while
reload 1 reused AC3:AC4 for a constant (RELOAD_FOR_INPUT). The emitted
constant load overwrote AC4 before DFSB 4,3. GCC reload inheritance
checked reload_reg_used_at_all only for the first AC of an equivalent
register. The later inheritance verification could cancel inheritance
without changing the already assigned overlapping registers. The
correction in reload1.c checks every constituent of the proposed
register group for class membership and use; if any is occupied,
free_for_value_p checks the entire group and rejects a conflicting
assignment. This retains legitimate inheritance, rather than disabling
optimization or changing hardware arithmetic constraints. The corrected
KI10 O2 sequence reloads the second constant into AC10:AC11 (octal).

The new scalar regression gcc-df-reload-overlap-v60w.c uses nonzero
continuation words and upward/downward pair forwarding, followed by
multiple live DF arithmetic/comparison operands. It introduces no
complex-type source. Both complete physical words are compared for
transport. The initial arithmetic check expected the redundant sign
of a negative result to be copied; native DFAD in SIMH leaves it clear.
An independent diagnostic read the low word 400000000000 on PDP-6,
000000000000 on KI10 and KS10, with identical high word 577400000000.
As in v60n, arithmetic checks compare the high word and all 35
significant continuation bits; raw transport remains bit-exact.

Original complex-2.c: 29/44 -> 44/44. Final scalar oracle:
17/44 -> 44/44. Guard replay: 2328 exact keys, 2240 PASS,
72 compile_only, 16 pre-existing run_fail (packed unaligned complex)
on both versions. All statuses equal individually; no new regression.
No runtime library or DAIMOS source changes. Native execution only;
no full sweep or exhaustive multiword allocation proof.

Evidence $HOME/tmp/gcc-smallest-first-v60g.0NFRhx4h:
complex-rtl-v60w, complex-probe-v60w, df-reload-probe-v60w,
df-overlap-{before,stage,stage2}-v60w,
df-overlap-oracle-{before,stage}-final-v60w,
df-overlap-guards-{before,stage}-v60w, df-overlap-installed-v60w.
Compiler-only install-v60w/local.tar.gz SHA256:
a8948cec17c546dacee6e58cb81114b388c4dfee4a30b74ec8888d456b31f3ee.
Installed cc1 SHA256:
6d404cd9eede500fe4b505a174e29a75fd71e67d9803753a5f3a687ba6af8e26.
Unchanged libgcc.a SHA256:
146472ccdf554efbce5df07aad61cc5f9c6d76c4c51eeaf8197b3020afcf3a77.
