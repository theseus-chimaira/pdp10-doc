# DSH exact-length function names and native SIXBIT equality (V46)

This dated report records its own revision and test scope, not the current
DSH status. Current state: DSH.MD. Open implementation work: DAIMOS TODO_USERSPACE.MD.

## Layout

The four fixed function descriptors shrink from 16 to 3 words each:
counted name pointer, AST pointer and used-node count. A null AST pointer
is the free-slot indicator. The preorder copy always places the root
at index zero, so a separate root field is unnecessary. The counted
name follows the AST, argument indices and packed token records in the
same allocation. Its capacity is exactly 1+ceil(length/6) words.
Preflight counts all required storage. Copy and pack must succeed before
the old allocation is retired. The previous restriction on replacement
during a function call remains. No new heap allocation, language limit
or change to function invocation semantics.

Native GCC shells use a shared wordwise SIXBIT equality routine for
both fixed objects and counted records. Compare length first, then full
words, then XOR and right shift to test only the significant tail bits.
Reject null or out-of-range inputs; do not read nonexistent payload
words. The portable C implementation exposes separate typed entry
points, so hosted struct padding is never reinterpreted as a count.
Alias name lookup uses the fixed-object entry. Function lookup uses the
counted-record entry. No canonical-padding dependency added.

## Size

Matched private GCC v260 V45 -> V46:

| Component | V45 | V46 |
|---|---:|---:|
| Chained minimal image (octal) | 022005 | 021771 |
| Chained minimal BSS (octal) | 004321 | 004235 |
| Chained minimal initial incl. stack/origin | 12518 | 12454 |
| Standard-111 monolithic initial | 14112 | 14048 |

Net -64 initial words (-52 BSS, -12 linked image). 166 words remain
to the unrounded 12288-word goal. Defined functions consume their actual
counted name words in the existing heap allocation, so the static saving
is not an equivalent runtime high-water saving. No stack reserve change.

## Tests and matched measurements

Testkit daimos-dsh-s6-equality-20261207-v46.{c,sh}: portable host and
native assembly called by GCC and KCC fixtures PASS. All 65 lengths,
12480 single significant-bit mutations per entry point per fixture,
dirty unused bits/words, unequal lengths, nulls and overlength rejected.
The full guest shells here use GCC; the KCC native fixture calls the
assembly comparison, not the KCC portable C implementation.
Extended host compact-AST test covers four function slots, exact
name allocation including 64 characters, source overwrite, replacement,
allocation refusal and active-call replacement refusal, full table,
complete release. RUN 4225 pairs both profiles, packed expansion and
group cleanup/BG recency host tests also PASS.

| Guest fixture | Probes |
|---|---:|
| V42 KCC kernel, V46 chained minimal | 120/120 |
| V42 GCC kernel, V46 chained minimal | 120/120 |
| V44 standard-111 system, V46 standard-111 | 139/139 |
| V46 wide RUN, observed | 10/10 |
| V46 nested SOURCE/functions, observed | 25/25 |

414 candidate probes pass; separate V45 wide control 10/10. All six
disks CLEAN, orderly HALT, zero DCS stalls/drops. TX counts 27397 each
full minimal, 28212 standard, 985 each wide, 1772 nested. No kernel
or installed tool change.

Matched v32 observer V45/V46 wide: BRK 14088, VM peak 14336, SP max
12625 unchanged. V46 nested: BRK 14040 (V45 14038), VM peak 14336,
SP max 13118 unchanged. Additional two heap words for the stored
one-character function name. Exact v34 no-reload oracle passes all
three observed runs: one parent startup, 2828 words / 29 READ;
workers primary only, 2394 words / 23 READ. Two workers per wide
run, three in nested. No further overlay loads. Full pressure and
DTFS/TSFS, standard optional overlay and remaining live job-control
acceptance still open. No new compiler defect, install or commit.

Evidence HOME/tmp/dsh-function-store-v46.QiI63t, final and standard
builds, observer-v46. Equality fixture HOME/tmp/dsh-s6-equality-v46.nE0Gej.
Guest directories under HOME/tmp:

    edcore-dsh-live-v4-kcc-off.v71Cso
    edcore-dsh-live-v4-gcc-off.6SBoP5
    edcore-dsh-live-v4-gcc-on.XhjAON
    edcore-dsh-live-v4-gcc-off.QG8ro3 (V45 wide control)
    edcore-dsh-live-v4-gcc-off.lfbSJl (V46 wide)
    edcore-dsh-live-v4-gcc-off.OzLFZB (V46 nested)

    minimal DXR 071733cf2461a66a97f0105e59ba3beb52c45d96cc43acee28b33a629596ec72
    DSHOVL02    98aeb4a91542cc9aa7bbd4350b177d0d171785c981d90f20ba051a8ee94fd54b
    standard    3c2d993794ecdc42f2a407035dc58e8c0ed550c131ad9f096c49cbffb5a8997a

No such lifetime change attempted here.
