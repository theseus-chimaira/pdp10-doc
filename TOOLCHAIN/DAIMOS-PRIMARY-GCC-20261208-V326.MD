# DAIMOS primary PDP-6 GCC cross compiler v326

2026-12-08. The installed v322 compiler, qualified and installed in
v325, is the default PDP-6 cross compiler. GCC source e18fc827;
cc1 SHA256 de3b1fa515fba2cb970c81f70f114146caff54d8be6756fab378f320f58d7403.
DAIMOS source 45c0ac1e and daimos-testkit 4425e2b adopt this default.

## Build and regression ownership

The PDP-6 kernel, userland, full and lowmem boot builds select
GCC from $PDP10_PREFIX/bin/pdp10-dec-none-gcc unless explicitly
configured otherwise. Select libgcc through that driver. Track
actual cc1 and archive dependencies. Compiler-specific v326 stamps
invalidate generated code on a GCC/KCC switch, including the public
command archive members. Preserve explicit COMPILER=kcc and the
existing KA10 default. Resumable testkit regression checkpoints
include the selected compiler/runtime fingerprint; an old compiler
result cannot silently qualify a new compiler.

KCC remains the independent native/self-hosting compiler. Native
DAS overlays and the standalone KCC-ABI libc.a remain explicitly
KCC-built products pending their own native size and ABI acceptance.
This does not require retaining an obsolete GCC installation.
Any subsequent incompatibility is repaired at its owning repository,
not hidden by falling back to an old compiler.

## Completed acceptance

- Fresh default 96K full disk-root PDP-6 image built successfully;
  201 printed GCC compilation commands, eight explicit KCC commands
  for the independent native DAS stages/overlay loader.
- Kernel KINIT-boundary test v643 PASS. Reusing the first boot's
  DIRTY D6FS volume encountered the existing CLEAN-only mount rule
  (?RT); d6fsck reported DIRTY seq 2. A fresh volume was verified
  CLEAN (seq 1), then booted without changes to the mount rule.
- Fresh ROOT login and guest probes LS /, PWD and ECHO all PASS.
- Existing compiler-selection regression PASS gcc. New test
  daimos-primary-compiler-v326 executes twelve real compilations
  alternating explicit KCC and default GCC in shared build locations
  for kernel, userland and a public command archive member. All PASS.
  The selected compiler's assembly and stamp are checked on each switch.
- Test fixtures live in daimos-testkit, including the versioned
  primary GCC smoke probe. No compiler implementation change.

Fresh final image SHA256 identities:
- kinit.dxr cbca4692d35deee406d6d4c7492ceb93bee7c5b32a85ca67455df36b55deffd1
- kcore.dxr 373f99d6c955d75a2bbfdf49455904f9f3e48ae2df58ab8f09d5066ec19dd66d
- dsh.dxr 017ed1786a97b201616d690ea8e4c4154882d018c5076dc9becfa5b8f42e2e93

Evidence directory: $HOME/tmp/daimos-primary-gcc-v326.t4dicF55.
This is the completed default-compiler cutover, not a full OS
regression sweep or Phase G closure. No KA10 work.
