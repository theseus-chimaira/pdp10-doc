# KCC v62h: initialize implicit function declaration attributes

KCC 1e8b4c4, pdp10-testkit c902c70a. primary() in ccstmt.c creates a
local temporary SYMBOL for an implicit function declaration. It
initialized Sclass and Stype but not Sflags, which funchk checks and
copies to the function symbol. Stack contents could introduce fake inline,
noinline or noreturn attributes. Initialize Sflags to zero, leaving the
existing type, storage class and explicit-attribute behavior intact. No
whole-symbol zeroing or extra stack allocation.

## Verification

Historical 920625-2.c repeated with the baseline: 15/16 runs had spurious
inline/noinline warnings. Reduced valid C89 fixture with 16 implicit
calls followed by matching definitions: 7/8 baseline runs produced false
warnings. Host build with -ftrivial-auto-var-init=pattern applied to
ccstmt.c: 16 false noreturn warnings baseline, zero candidate.

Registered check: 64 repeated implicit compilations (four CPUs,
opt/noopt, C89/GNU89), 8 explicit GNU attribute warning controls. Normal
candidate, poisoned-stack candidate and installed binary pass; poisoned
baseline fails. New semantic fixture: 22/22 pass. Differential compile of
historical 1042 cells plus 22 new cells (594 distinct commands) between
v62g and v62h: all compile statuses and assembly identical; diagnostics
excluded intentionally. No full historical runtime rerun. Installed binary
also passes v62g assembly check and all 256 v62f prototype checks.

Focused host-built integrated and split phase compilation of the ordinary
byte, packed byte and implicit fixtures: byte-identical assembly in all
phase paths for v62f/v62g/v62h at -O and -n. All six final v62h full
split-phase assembly PDP-6 executions pass. Full phase identity suite
blocked by pre-existing KGEN SIGSEGV on optimized ccpp.c, independently
reproduced on all three versions. This is the next compiler priority.

PDP-6 optimized ccstmt text 9378 -> 9379 words; data=2, BSS=23 unchanged.
No native guest self-hosting, peak RAM measurement or timing benchmark.

## Installation

Evidence: HOME/tmp/kcc-implicit-flags-v62h.Ei6wo1 and
HOME/tmp/kir-v62gh.cmrrEJ. Combined v62g/v62h host executable installed
via install-v62h/local.tar.gz into PDP10_PREFIX; previous binary retained
in install-v62h/previous/kcc. Installed binary verified byte-identical.
No native phase images or libraries replaced; no DAIMOS source changes.

- kcc SHA256: 1126841046562580ce1935b0ba248e875f16897f11d33e8df64eecbef7ae61e7
- local.tar.gz SHA256: 71f51d470c1c8c37710ba4b7e49ae30f2283f53b2107cb149d304984795d4bc3
