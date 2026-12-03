# PDP-6 execution-price model v18: mixed fast-AC/core BLT

Testkit commit 200966f9. Follows v17; no GCC source change.

## Callee-save transfer policy

The fixed-stack-slot register save/restore path uses AC0 as a BLT
control word and AC17 as the stack index. On the PDP-6 the scalar
alternative needs one MOVE or MOVEM per register. BLT requires three
instructions including MOVEI and HRLI setup, so its existing threshold
of four consecutive registers saves code words. A three-register BLT
would have equal size and must justify itself on speed.

The new model composes the existing Type 166 word instruction,
full-width effective-address and memory-transfer schedules. The
mixed fast-AC/core path cannot use the core/core BLT envelope:
one side of each transfer is fast AC memory. The model accounts
for core bank availability, full-width index carry delay, compare
and paired increment latency. Setup is included separately.

The three-word comparison admits a conservative proof within this
memory-system model: the BLT minimum is 25047 ticks for save and
27767 for restore; the scalar maximum is respectively 18093 and
25413 ticks. Thus an equal-size three-register BLT cannot win.
For four or more registers BLT saves instruction words. It remains
the appropriate choice under the RAM-first policy even where scalar
MOVEM is faster. This result compares the existing fixed-slot
alternatives only; PUSH/POP frame selection is not changed.

## Measurement and validation

The independent testkit fixture measures the actual instruction
encodings with AC0 control and AC17 indexing, all contiguous spans
of the seven ACs from 010 through 016, six core bases, four offsets,
and two stack count halves. It verifies transferred values, adjacent
guards, and the instruction boundary. An initial fixture error
placed a lower guard at AC17 for a block starting at 020; the guard
is omitted there because AC17 already has an independent check.
The corrected fixture yields 2688 sequence alternatives and 16128
individual instruction intervals, all exactly matching the static
model. Sequence totals sum measured IT0 intervals; these are not
whole-function elapsed measurements or physical hardware timings.

| Registers | Save scalar | Save BLT range | Restore scalar | Restore BLT range |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 5650 | 15802-16357 | 8471 | 18367-18697 |
| 2 | 11300 | 20507-21057 | 16942 | 23762-24127 |
| 3 | 16950 | 25202-25757 | 25413 | 29122-29512 |
| 4 | 22600 | 29927-30457 | 33884 | 34522-34907 |
| 5 | 28250 | 34602-35137 | 42355 | 39857-40257 |
| 6 | 33900 | 39307-39837 | 50826 | 45267-45627 |
| 7 | 39550 | 44002-44532 | 59297 | 50632-50997 |

All values are logical ticks in the sampled domain. The four-word
threshold is retained rather than adding compiler code that always
chooses the same policy. Restores of five or more registers are
faster with BLT in every sample, while saves trade speed for size.
No additional compiler performance gain is claimed.

Replay: misc/compat/test-aap-price-callee-blt-v18.sh (enabled).
Model: tools/derive-pdp6-callee-blt-price-v18.py.
Manifest: manifests/PDP6-CALLEE-BLT-PRICE-20261203-V1.tsv.
Manifest SHA256:
c80ff1f3231c5d82a0758eb7e32f04a470b3bdf778a76f694c6500d392342f45
AAP source revision: 8bb0fea122bb488c17fcf40981e5c52ea04dfe52.
Replay reproduces the manifest byte-for-byte; ownership audit:
696 scripts, zero issues. The initial missing delegated model entry
was corrected. Evidence: HOME/tmp/pdp6-callee-blt-v18.iynsqz3P.

Scope remains an uninterrupted single-bank Type 161C/162 fixture,
ordinary nonwrapping stack slots, no operand aliases or other memory
configurations. Generic structure-return overlap paths and other
block callers remain separate. No new compiler binary was built or
installed; the v17 paired regression result remains the latest.
The outstanding native arithmetic changes were not touched. Remaining
work includes exceptional instruction forms, targeted byte-cost and
optimizer-consumption validation, full source/assembler/runtime
reachability, clean-only validation and deployment. The strict
deployment gate remains open.
