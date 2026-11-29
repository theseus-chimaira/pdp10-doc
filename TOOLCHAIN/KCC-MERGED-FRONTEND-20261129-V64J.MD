# Native KCC v64j: merged public driver and preprocessor

Compiler e8c2d71, parent 2b90c2e (v64i).
DAIMOS-testkit 1c295c2.

The native KCC executable now preprocesses in-process instead
of RUNning a separate KCPP child and WAITing. On successful
preprocessing, it constructs the existing counted SIXBIT EXEC
request and replaces itself with KPARSE. KPARSE, KGEN and KOPT
continue to EXEC the next phase as before.

There are four distinct native executable images. KCPP.dxr
remains a byte-identical compatibility copy of KCC.dxr for
existing boot staging and phase tools. Invocation as KCPP
selects standalone token output; KCC -KPT selects that same
mode explicitly. No separate child process is created for
ordinary public compilation. The KPTB intermediate still
resides on scratch storage. KIR5 and KPCODED are unchanged.
Both host cross-build and native self-build rules link the
driver and preprocessor together. No DAIMOS source changes
are required for the existing compatibility staging paths.

Public KCC preserves the original one-source compile-to-
assembly argument contract, including -O output, -N noopt,
and the existing preprocessor switches. Native KGEN still
targets PDP-6/GAS, so the public front end defaults to that
target and rejects incompatible targets instead of silently
generating code for a different CPU. Standalone token mode
retains other preprocessing targets. Target and dialect
options and language profiles now reach KPARSE as well.
Private -T carries a target option (not -X, which is the
KPARSE continuation pathname). Private -Z disables parser
optimization as well as generator optimization. Native
SIXBIT uppercase switch values are normalized on receipt.
These correct pre-existing phase option inconsistencies.

The driver validates argument counts and output path lengths
before opening scratch files. Failed preprocessing, failed
EXEC and fatal diagnostics clean up the driver's temporary
files. Preprocessor open/close errors are detected; the
output stream is closed before fatal scratch cleanup.
Successful EXEC does not return. KPARSE owns the consumed
scratch path thereafter. Arbitrary external termination
and later-phase fatal cleanup are not new guarantees.

## Static native DXR image plus BSS (36-bit words)

| Phase | v64i | v64j | Delta |
| --- | ---: | ---: | ---: |
| Public KCC and KCPP (combined) | 39981 | 35106 | -4875 |
| KPARSE | 60910 | 60961 | +51 |
| KGEN | 69830 | 69830 | 0 |
| KOPT | 29257 | 29257 | 0 |
| Total distinct images | 199978 | 195154 | -4824 |

KGEN and KOPT byte-identical to v64i. Count the KCC/KCPP
alias only once for distinct-image footprint. The two
installed pathnames can occupy separate disk storage;
this is the deliberate compatibility tradeoff. During
preprocessing, the old separate 6300-word parent image
is no longer needed. Static frontend savings relative to
the former simultaneous parent+child images are 4875 words.
No actual peak heap/stack, physical residency or speed
measurement is claimed. KPARSE is 479 words below the
hard static ceiling; KGEN remains 8390 words above it.
Temporary over-limit growth permission remains in force.

## Validation

- All native executable links passed; KCC and KCPP are
  byte-identical in the native build and staged installation.
- Actual hosted merged preprocessor with mocked EXEC/unlink:
  old KPTB identity, both standalone invocation modes,
  exact counted SIXBIT EXEC arguments, forwarded language
  and target options, and -Z KIR5 equality.
- Missing source, ordinary and fatal preprocessing errors,
  output open/flush failure, failed EXEC, incompatible
  native target and argument bounds passed. Standalone
  non-PDP-6 preprocessing remains usable.
- Actual cross-built driver assembly executes on PDP-6
  with the real ABI header and mocked preprocessor/kernel
  entry points: EXEC request, cleanup counts and dispatch
  verified. Entry symbol alone renamed for the fixture.
- Integrated/split phase gate passed 80/80.

Evidence HOME/tmp/kcc-merge-v64j.ZLfWCg
(native.log, phase.log, test-final.log, native-test.log,
stage.log, local.tar.gz).
Hosted test HOME/tmp/kcc-merge-test-v64j.4614zyvt.
Native driver test HOME/tmp/kcc-merge-native-v64j.l_bx7528.
Archive SHA256:
d78de0216980e2586e4fd330ebf8259380ce78ae843c172007c51d2963f3ad30.
Staged only; installed bootstrap unchanged. Complete native
compiler execution and destructive EXEC peak physical RAM
under DAIMOS remain outstanding. Native self-build recipes
updated but not executed inside DAIMOS.

Next: induction recognition from KGEN to KPARSE. Retain
physical register allocation in KGEN.
