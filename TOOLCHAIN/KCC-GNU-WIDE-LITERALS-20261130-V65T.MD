# KCC v65t: diagnosed wide bit-pattern truncation

KCC 25165eb; PDP10-testkit 4e0fb84d; parent b456f2b.
All changes remain on kcc-repair-20261130-v65s. The shared main
branches and compiler installation are unchanged.

## Compatibility contract

The two imported wide-shift tests select 71-bit execution but use
some 72-bit hexadecimal bit patterns in their reference tables.
The old ordinary-expression literal reader computed the canonical
low 71 bits, then unconditionally diagnosed overflow as an error.
Historical GNU C allows diagnosed truncation of oversized integer
constants; the target GCC source treats nondecimal constants as bit
patterns. KCC now permits the existing modulo-71-bit value for
explicit nondecimal LL/ULL constants in its GNU/KCC compatibility
dialect, with a truncation warning. Type selection remains based on
the canonical value and explicit U suffix. Strict C, decimal/narrow
overflow, malformed digits and suffixes retain hard diagnostics.
No change to the independently implemented #if integer reader.

The cooked-token stream adds a lexical diagnostic event to KPTB.
The producer records the deferred event; the consuming lexer owns
the dialect-specific warning/error at the source location. Old
KPTB streams remain readable; old consumers reject the new event.
KIR7, KPCODED v26, PCODE storage and allocator behavior are unchanged.

## Verification

- All four original ashldi-1.c/ashrdi-1.c PDP-6 opt/noopt cells
  compile, link and execute with unchanged source/assertions.
- 226 integrated GNU/strict diagnostic controls, including maximum
  valid literal, narrow and decimal overflow, malformed suffix,
  hex/octal/binary and signed/unsigned wide bit patterns.
- 14 actual KCPP/KPARSE diagnostic controls.
- 82 integrated/split-phase identities.
- 466 wide execution and 98 compile-only cells.
- 392 policy guard keys/statuses identical (140 pass, 252 policy_fail).

Exact transition manifest:
pdp10-testkit/manifests/PDP10-KCC-WIDE-GNU-REPLAY-20261130-v65t.tsv.
Historical raw audit and unsupported 2008 entries preserved.
Configured actionable failures: 418 (34 compile, zero link, 252
policy, 132 other runtime, zero timeout).

## Native footprint and staging

Decimal 36-bit words, same configuration as v65s:

| Phase | Image | BSS | Total | Delta v65s |
| --- | ---: | ---: | ---: | ---: |
| KCC/KCPP | 31850 | 3464 | 35314 | +30 |
| KPARSE | 58508 | 3301 | 61809 | +29 |
| KGEN | 59214 | 1400 | 60614 | 0 |
| KOPT | 26001 | 3785 | 29786 | 0 |

All native images link and pass DXR validation. Native compiler
execution and dynamic RAM remain unverified. Size optimization
remains suspended during failure repair. Producer ring 64, KOPT
window 256 unchanged.

Evidence: $HOME/tmp/kcc-wide-gnu-v65t.qkGeBS5N/.
Host package install-v65t/local.tar.gz SHA256:
2ecec2a44a08b2208b4a53e487e57d23ca414966bcdeffd7b3f1627468a3dd12.
Installed only into isolated prefix-v65t; executable SHA256:
657cba1934d9f73e3cbee1d727babf33a154d67af70e164608a97fa5f407fea6.
Shared PDP10_PREFIX remains v65q.

## Remaining compilation work

920625-2.c (22 cells) has block-scope static void declarations
of freeReturnStruct followed by an implicit-int definition.
builtin-noret-1.c (8 cells) calls undeclared _exit, then supplies a
static void definition. Historical target GCC accepts both at O0/O2
(gnu89 with target macro); assembly proves external freeReturnStruct
and non-exported _exit. This is a specific legacy GNU compatibility
difference, not proof that KCC's general type checking is defective.
KCC retains incompatible hidden-linkage diagnostics from v61y.
A safe extension must preserve symbol identity and the ABI across
already emitted references and distinguish implicit from explicit
declarations. The noreturn optimization oracle must not be bypassed.
Neither group was repaired or reclassified in v65t.
Four other cells require genuine math.h and pow/floor library support,
not declarations or stubs alone. Compile stage remains unfinished.
