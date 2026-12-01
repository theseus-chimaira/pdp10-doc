# Installation privilege and PDP-10-only GCC (2026-12-01, v1)

All 15 standalone repositories use byte-identical install-priv-v1.sh.
Builds run as the invoking user. Install targets without build
dependencies are used for make-based tools; GCC's legacy make install
runs against a private staging tree, then a completed tree is
published file by file. Native binaries are replaced atomically.
Snapshot source files are prepared unprivileged and published with an
atomic stable alias. The helpers require no installed project tools.

PDP10_INSTALL_PRIV defaults to auto. It checks destination writability,
including missing directory ancestors and mixed ownership. always
requests elevation; never refuses an unwritable destination. Already
root users need no elevation. Prefer authorized doas, then sudo;
noninteractive authorization is tried first. DOAS and SUDO override
command names/options. GCC retains PDP10_GCC_INSTALL_PRIV as an alias.
An installation error is not retried through another provider.
Individual replacements are atomic, not an entire prefix transaction.

GCC e7560fec removes 44 non-PDP10 backend directories (875 files);
only gcc/config/pdp10 remains. Host/build configuration now uses
generic POSIX feature checks, independent of target machine selection.
Non-PDP10 targets are explicitly rejected. Legacy non-POSIX host
implementations belonging to the removed backends are no longer
supported. PDP10 CPU selection and existing PDP10 target variants
are retained; only pdp10-dec-none was rebuilt. Generic source and
language components outside these backend directories remain.

GCC 06b810ef stages all compiler and runtime installation steps, then
publishes using the privilege helper. The assembler link remains
relative for a same-prefix installation; a different bootstrap
prefix is allowed with an explicit external assembler path. Verification
compares executable identity, not pathname spelling. No host-as
fallback is accepted.

## Acceptance

Full pruned GCC build and isolated installation succeeded on Alpine
x86-64. The rebuilt libgcc.a is byte-identical to the installed
reference. All 33 selected shift-boundary CPU/optimization cells
passed. Six focused suites passed (SOJA, math, heap, C99 inline,
direct ABI and direct ABI v1735). The original live compiler was
not replaced by the separately configured isolated build.

Real protected-prefix installs using doas passed for DAIMOS,
daimos-tools, DAS, KCC, GCC, PCjs, PDP10-JS and pdp10-doc. Real sudo
fallback passed using the documentation installer. Mixed writable
prefix/unwritable bin and never-mode rejection passed. KCC's common
archive parity in the protected prefix passed. The other build
entry points use the same tested helpers; their complete protected
builds were not repeated.

Testkit 99529d47 registers build-install-priv-v1 and
gcc-pdp10-only-config-v1, both passing. The latter verifies five POSIX
host aliases and two non-PDP10 target rejections. These are configuration
checks, not full builds on every host. All ownership and inventory
audits pass. No full compiler-matrix replay is claimed.

Evidence: HOME/tmp/gcc-pdp10-only-build-v1.GPIqgrt9 and
HOME/tmp/p10-priv-install-v1.wqtNIyIw.
