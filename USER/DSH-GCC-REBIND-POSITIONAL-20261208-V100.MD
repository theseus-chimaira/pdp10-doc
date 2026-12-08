# DSH GCC V322 rebind and compact positional state (V100b)

## Compiler rebind

Use the newly installed PDP-6 GCC V322, deployment qualification V325,
source e18fc827. See TOOLCHAIN/GCC-PDP6-COMBINED-REPAIR-INSTALL-20261208-V325.MD.
The driver version string alone does not distinguish these builds.
Installed cc1 SHA256 de3b1fa515fba2cb970c81f70f114146caff54d8be6756fab378f320f58d7403.
Previously used private V260 r4 cc1 SHA256
05c90a3705e0bdbd63c1807b64fb9b0f06f4f0a4e0733fd4345a03333b971009.
Selected native PDP-6 libgcc archive hashes respectively
2b04b3b2dd19b46ce6565d5ab870744f664f85793f5e9007eca7258ab9ceda6a
and 701a05248c800e67a9a132ec624190c361f8e1a0ab77618aeaaa075698888a04.

Recompile all 13 V99 C translation units with each compiler, matching
source, flags, private header, existing audited unused-entry removals
and retained native routines. Resident and overlay DOBJ identities
13/13 exact for each compiler against V99, including init, loader and
interactive. Same KCC-built archive and host linker. Both linked DXR
and both overlay bundle identities exact V99 for each compiler, despite
changed selected libgcc archive. Verified repeat with hash gates.
Thus no size or execution difference in this exact DSH image. Prior
runtime evidence remains applicable to the byte-identical images; this
is not an independent full-system compiler qualification. The comparison
of the 924 natural C cells in V325 was against the former installed
compiler, not necessarily the private V260 used for DSH. Subsequent
private DSH experiments use the installed V322.

## Positional state compaction

The complete compact shell uses counted startup and nested argument
views only. The obsolete fixed-object args pointer is always null;
arg0 always points to identity, initialized by startup and preserved
by the V93 function semantics. Remove both fields from the private
state layout. SOURCE and function calls save/restore the counted view
and count, including caller inheritance and SHIFT. Expansion reads
identity directly, uses counted argument records, shares numeric
status/count expansion, and removes redundant mask-null checking.
Equivalent variable-name classifier. No new handwritten ASM, change
of public kernel ABI, language limits, or stack reserve. Native
variable helpers address the unchanged first state member vars.
All 13 C translations rebuilt; regular production state untouched.

| Private minimal | V99 | V100b |
|---|---:|---:|
| Executor TEXT | 4895 | 4872 |
| Expansion TEXT | 250 | 238 |
| Main BSS | 150 | 148 |
| Startup overlay TEXT | 422 | 420 |
| Resident image octal | 016640 | 016575 |
| Resident BSS octal | 003403 | 003401 |
| Resident BSS decimal | 1795 | 1793 |
| Parser window | 1578 | 1578 |
| Initial VM words | 10419 | 10382 |

Net -37 initial, deficit142 to10240. No reduction of fixed quote mask
array or wide RUN staging yet. The initial V100 candidate passed
177/178 on each V91 kernel but failed login-profile-error-status.
Inspection showed quoted local header lookup in the interactive
implementation selected the old layout despite -I priority. The
private V100b build preincludes the authoritative private dsh.h for
all C translations; the guarded header prevents a second definition.
Actual generated interactive overlay changes one status-store operand
from octal 0134 to 0132. No size change, no compiler defect. V100 is
rejected, retained solely as the negative control and base of the
V100b frozen replay. Do not mix state-offset-bearing objects.

## Qualification

Native actual V85/V100 expansion fixtures, both state layouts with
identical logical arguments, GCC V322/KCC SIMH/AAP 8/8 PASS. Includes
identity, empty and missing args, shifted view, 24 args, numeric,
variable and bracketed expansion, literal/quote bits, partial overflow
and exactly-once lookup. Whole-fixture AAP GCC75198->75118 (-0.106%),
KCC98003->97929 (-0.076%). Includes reference checks, not whole-shell
timing. Corrected V100b full178/178 each V91 GCC/KCC kernel,356/356
including original V98 suite and eight V99b nested glob probes. Both
CLEAN and orderly HALT. PS12288 words observed, not peak. Kernel
fixtures retained to isolate userland change; not a new GCC kernel
build. Both manifest pairs valid; exact source rebuild and independent
frozen-input replay reproduce all four hashes. Full native KCC compact
shell, production integration, standard/tape and pressure/high-water
qualification remain open.

V100b normal DXR e95df851a8ccc0c871313d33187220bfab9d1c75542b27fc00304d11f5e998be
V100b normal bundle 7c27372db0e0f4a410d97813344f88fc0ed980fb8d7b4a0397eac4ca269ce4ba
V100b STRIP DXR a7d0972291c7eaf79ee1e427d749cfcb31298559a31794a47cf536e426201e58
V100b STRIP bundle 05b89ae35c8a91183c081366668d414da49a29c763a618986a59907e01c20f09

Testkit tests/experiments/daimos-dsh-compiler-rebind-20261208-v100.py,
daimos-dsh-positional-link-20261208-v100b.py,
daimos-dsh-executor-20261208-v100.c,
daimos-dsh-expansion-20261208-v100.c,
daimos-dsh-init-20261208-v100.c,
daimos-dsh-positional-expand-20261208-v100.c/.sh,
dsh-v100-replay-20261208 (rejected) and dsh-v100b-replay-20261208.
Evidence HOME/tmp/dsh-gcc-rebind-v100.mt4VqD and .ywwrya95,
dlink-strip-dsh-v76.91anpbpd and .5qpsuy39 (V99 rebind),
dsh-positional-v100.UwhYMk,dsh-positional-expand-v100.IJ7Y15,
dsh-positional-link-v100.n5jur12j (rejected),
dsh-positional-link-v100b.51f3215a and .c2qn5zo3,
dlink-strip-dsh-v76.8w21wqhq and .zlanaycu,
dsh-v100b-replay.767h39up,dlink-strip-dsh-v76.56ft_hu_,
edcore-dsh-live-v4-gcc-off.AP3Iw0,kcc-off.i5TjyR.
No new compiler installation, production shell installation or commit.
