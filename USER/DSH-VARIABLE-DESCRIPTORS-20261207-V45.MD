# DSH native one-word variable descriptors (V45)

This dated report records its own revision and test scope, not the current
DSH status. Current state: DSH.MD. Open implementation work: DAIMOS TODO_USERSPACE.MD.

## Layout and lifetime

The V44 variable table used 64 two-word descriptors (metadata and
payload pointer). PDP-6 logical addresses need only 18 bits. V45
stores the pointer in RH and all metadata in LH, without reducing
any language or variable capacity. LH, from most to least significant:

    occupied:1 export:1 reserved:2 value-length:7 name-length:7

RH is the 18-bit logical heap pointer. A free slot is entirely zero.
Names and values retain their independently bounded 64-character
SIXBIT representation and actual-length packed heap storage. Variable
slot order and replacement semantics are unchanged. Allocate the
replacement before retiring the old payload; refusal leaves it intact.
Unset clears the full descriptor before returning its payload. The
native implementation uses HLRZ/HRRZ and HRR; slot indexing no longer
multiplies by two. The C RUN encoder extracts the new lengths and
pointer through the header contract. Hosted tests keep a full host
pointer, rather than truncating it to 18 bits. Both native compilers
select the one-word ABI and are checked by the target fixture.

## Size and alternatives

Matched private GCC v260, V44 to V45:

| Component | V44 | V45 |
|---|---:|---:|
| Native variable object TEXT | 262 | 256 |
| Chained minimal image (octal) | 022011 | 022005 |
| Chained minimal BSS (octal) | 004421 | 004321 |
| Chained minimal initial incl. stack/origin | 12586 | 12518 |
| Standard-111 monolithic initial | 14180 | 14112 |

Net -68 words in both profiles (-64 BSS, -4 image); no additional
heap allocation. 230 words remain to the unrounded 12288-word goal.
No rounded VM gain yet. Completion remains independently gated.

Two packed builtin lookup experiments were built before this change.
The simple canonical-padding comparison saved only 11 words; its
raw padding sensitivity differs from the original counted comparison.
The explicit length-tagged and masked variant instead added 7 words.
Both rejected; original builtin classification retained. The suspected
GCC dynamic-shift register issue is not a defect: MULI writes an AC
pair and canonicalization consumes its low word. Standalone reproducer
assembly retained for v260, installed GCC and private v265. No compiler
changes or workaround. Source emitter format unchanged. Cross-object
literal pooling and actual-length function names remain open.

## Acceptance

Native testkit daimos-dsh-var-word-20261207-v45.{c,sh}: actual native
assembly variables and SIXBIT primitives, bounded fixture allocator,
both KCC and private GCC v260. All 64 slots filled and checked, name
lengths 1..64, value lengths 0..64, export preservation and clearing,
full-table refusal, injected allocation refusal preserving old metadata,
replacement from lookup scratch, slot reuse, complete release, no
double free and unchanged adjacent state. Initial fixture link lacked
__test_exit; added it and reran both compilers successfully. The fixture
allocator does not replace the real heap in live guest tests.

Host RUN encoder both feature profiles (all 4225 length pairs), packed
expansion, startup, group cleanup/BG recency and builtin classification
pass. Native live D6FS 96K guests use V42 kernels and V44 system fixture
with the V45 shell and matched V40 private DCS SIMH:

| System | Shell | Probes |
|---|---|---:|
| KCC | chained minimal GCC | 120/120 |
| GCC v260 | chained minimal GCC | 120/120 |
| GCC v260 | standard-111 GCC | 139/139 |
| GCC v260 | chained minimal wide RUN, observed | 10/10 |
| GCC v260 | chained minimal nested SOURCE, observed | 25/25 |

414 candidate guest probes pass; separate V44 wide control 10/10.
All six orderly HALTs, D6FS CLEAN and no DCS stalls/drops. TX counts
27397 for each full minimal, 28212 standard, 985 each wide, 1772 nested.
No changes to kernel or installed tools.

Matched v32 VM/I/O observer, both resident identities in one private
simulator: wide V44 and V45 BRK 14088, VM peak 14336, SP max 12625.
Nested V45 BRK 14038, VM 14336, SP 13118 (194 stack words remaining).
The v34 exact no-reload oracle passes for all three observed runs.
Interactive parent loads 2828 words once (one OPEN, two SEEK, 29 READ,
one CLOSE); each worker loads only the 2394-word primary bundle (one
OPEN, two SEEK, 23 READ, one CLOSE). Two workers in each wide run and
three in nested. No extra reads in loops, functions or SOURCE. This
renews the no-reload evidence missing in V43. Full pressure, standard
optional overlay, DTFS/TSFS and remaining job-control gates still open.

Evidence root HOME/tmp/dsh-packed-tables-v45.DQi3jf; native fixture
HOME/tmp/dsh-var-word-v45.kkLX8X. Guest directories under HOME/tmp:

    edcore-dsh-live-v4-kcc-off.su2esg (full minimal)
    edcore-dsh-live-v4-gcc-off.GX4Xxu (full minimal)
    edcore-dsh-live-v4-gcc-on.FsEIZX (full standard)
    edcore-dsh-live-v4-gcc-off.mbgWCI (V44 wide control)
    edcore-dsh-live-v4-gcc-off.TFAbRY (V45 wide)
    edcore-dsh-live-v4-gcc-off.7uSXDz (V45 nested)

    minimal DXR be346d90ff48e5eeb2be75ddc379b029c85c8eb23add66a9563fa92316c234ab
    DSHOVL02    b6fe4ae7a31b9fc20573e5456ad5dbd2034e686991a327e320878fd5925991f6
    standard    585383d6f7b24ef550461dd83829233197435df0f4ec403a82d40e37c7bc45a9

No install or commit.
