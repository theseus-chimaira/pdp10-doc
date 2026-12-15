# Host tool source and installation ownership

## Mandatory build order

Install daimos-tools into PDP10_PREFIX before building or installing
DAIMOS. daimos-tools is the single source and installation owner of
the common host object, media, storage, runner and SIXMD checker
programs, their shared format headers and simulator configuration
files. The host build uses C99, Wall, Wextra and Werror. IMG2DPIC uses
the canonical C implementation with ImageMagick MagickWand development
headers and libraries available through pkg-config.

DAIMOS/tools/host retains only its OS-specific host programs
(MKAUXSTORE, MKDTFS and CSIX) and build scripts. Native object tools,
native SIXMD bundle I/O, native libc and manuals remain in DAIMOS.
The D6BLOCK CLI moved to daimos-tools with its existing block codec.
The older IMG2DPIC Python implementation is retired.

DAIMOS uses the installed common executables under PDP10_PREFIX/bin.
Its native DSH build compiles the single descriptor source installed
in PDP10_PREFIX/share/daimos-tools/libhelp with the native compiler.
The same three files (sixmd-desc.c, sixmd-desc.h, sixmd-bundle.h)
are the inputs to the host checker. This is a package installation,
not a second maintained source tree. KCC source staging takes
pdp10-sixbit.h from PDP10_PREFIX/include.

The old 35 duplicate host sources, three library mirrors and five
duplicate simulator configuration files are removed from DAIMOS.
There is no fallback host compilation, bootstrap runner or shared
installation owner-transfer mode. The daimos-tools installer removes
the obsolete owner markers and former duplicate simulator configs.
Each repository installs and uninstalls only its own files. Install
the matching daimos-tools revision before building the new DAIMOS
source. The live prefix has not yet been migrated.

## Scoped qualification

On Alpine x86-64, all 26 shared/transferred executables from the
strict C99 host build match the previous integrated build byte for
byte. The three remaining private DAIMOS programs also match.
The existing installation regression verifies refusal before the
prerequisite is installed, legacy marker removal, exclusive
ownership, reinstall and both uninstall orders. Existing source
parity tests now check single source ownership; semantic folded TEXT
boundary, D6FS/TSFS, SIXMD profile (102 manuals and 35 controls),
DSH semantic/FD ownership and IMG2DPIC checks pass.
The independent tool suites pass 8/8; DAIMOS host-tool regressions
pass after correcting the obsolete two-word DXR fixture to the
canonical three-word header. No production format changed.

Fresh standard-101 GCC DSH matches the old build byte for byte,
16301/16384 initial VM words. A fresh private native KCC bootstrap
and a PDP-6 96K disk image build pass. D6FS is CLEAN (179196 blocks,
816 FCBs). The current host codec matches the reference for 26 real
boot DXRs, DSH and eight stress streams (80837 source words), with
seven malformed/trailing stream rejections. No live prefix update,
fresh guest execution, complete historical replay or four-host
qualification is implied.

Evidence: HOME/tmp/host-tools-consolidation.DNRjnK9c.
Previous dual-source design and qualifications are retained in
pdp10-doc Git d9457ad under HOST-TOOL-SOURCE-SYNC-20261213-V1.MD
and HOST-TOOL-SOURCE-SYNC-20261213-V2.MD. Historical test IDs and
measurements keep their original meaning.
