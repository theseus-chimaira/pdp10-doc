# GCC packed bit-field conversion correctness v27

GCC ccf81aa8; testkit 2f73e9b9. Discovered during the integer
conversion cost audit following Type 166 pricing v26.

## Defect and correction

The static packed SI fragment recognizer assumed that any packed
field whose declared type occupies four storage units is a full
36-bit scalar. A narrow bit-field with an int declared type also
meets that test. For a packed record containing a three-bit prefix,
a signed 17-bit field and an unsigned 17-bit field, the final
unsigned field occupies bits 20 through 36. Its last bit must be
read from the high bit of the next physical word. The old output
recognized that word as a logical nine-bit fragment of another
field, producing LDB from the original word and a pair of shifts.
The final RTL still contained the correct physical word address;
the error was in late output, not layout or field storage.

The fragment recognizer now requires DECL_SIZE to be a constant
equal to BITS_PER_WORD, in addition to the existing type-size
condition. Use UNITS_PER_WORD instead of the literal four for
the latter. The recognizer's intended full-width fragment domain
is retained. The corrected final sequence reads MOVE 1,v17+1 and
LSH 1,-043 (octal 43 = decimal 35). No pricing change is made.

## Validation

gcc-pdp6-packed-convert-v27.c tests packed signed and unsigned
fields of widths 7, 9, 13, 16, 17, 18, 19, 20, 27, 32 and 35.
Six input values per width include zero, one, sign boundaries,
the first out-of-range bit and all ones. Assignment results and
subsequent volatile field reads are compared with host-generated
integer references (264 checks per execution).

All eight focused baseline configurations fail at check 103,
the unsigned 17-bit assignment of one. All eight corrected
configurations pass (PDP-6 native and base, O0/O1/O2/Os, AAP).
Six additional executions pass on PDP-6, KA10 and KI10 SIMH at
O2 and Os. These are bounded regression checks, not exhaustive
coverage of every packed record layout.

The previous 904 successful cells retain identical assembly,
resident and object words, ticks, and instruction intervals,
using the same archive, model, schema and oracle. The complete
corrected 912-cell profile passes with 4479486 priced intervals,
149 observed opcodes and zero unpriced intervals. Script ownership
705 scripts, zero issues.

| Metric (904 paired cells) | Baseline | Corrected |
| --- | ---: | ---: |
| Resident words | 992445 | 992445 |
| Object words | 473973 | 473973 |
| Logical ticks | 31795633434 | 31795633434 |
| Instruction intervals | 4448882 | 4448882 |

Evidence: HOME/tmp/gcc-pdp6-convert-v27.NtsOFmC0.
Baseline cc1 SHA256:
d57ccc34102c7f0861c4af4d83093baaeefb8107f5b7b269ebd0d078d4d8502a
Corrected cc1 SHA256:
80c3c7987749ed26f4aaeca733bf3e94f0d0ec2b01c863a374de56fdaf2c5012
Shared libgcc SHA256:
afeb6d6357e2065027fe1ca3e975f3f62fa657d31551ad524c72b57f516679c9

## Open audit items

Integer conversion pricing was deferred in favor of correctness.
The late zero_extended_p/sign_extended_p proofs need separate
review of mask widths, compositional bit bounds, SUBREG physical
representation and the immediate operand range in sign_extendsi.
No additional failing witness for those concerns was established
by this milestone. They are not certified by the packed-field
regression. Existing outstanding native subtraction/division
worktree changes remain in the private builds, outside the commits.
Clean-source validation, remaining conversion prices, complete
reachability and deployment gate remain open. No installation,
push or DAIMOS source modification. Deployment remains NOT READY.
