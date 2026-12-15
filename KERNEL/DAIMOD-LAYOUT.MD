# DAIMOS BUILT-IN AND RUNTIME MODULE LAYOUT

STATUS: CURRENT BOOT-MODULE IMPLEMENTATION; RUNTIME LOADING IS POST-1.0.

SOURCE OF TRUTH:

```TEXT
system/kernel/modules/module.h
system/kernel/modules/module_table.s
system/kernel/modules/module_minit.c
system/kernel/modules/module_runtime.h
system/kernel/modules/module_runtime.c
system/kernel/modules/module_runtime_pdp6.s
system/kernel/boot/kinit.c
system/kernel/mm/mres.h
system/boot/pdp6/Makefile
```

THE OLD DMANIF MANIFEST, SEPARATE KRES PAYLOAD AT 000040, AND OPAQUE INIT
STREAM ARE NOT USED BY THE CURRENT SYSTEM.

## BOOT IMAGE

STAGE1 LOADS OR DECOMPRESSES ONE COMPLETE KINIT/KCORE IMAGE AT 030000 AND
ENTERS KINIT THERE.  KINIT CONTAINS THE BUILT-IN MINIT TABLE AND the packaged
MRES images required by the selected build profile.

KCORE BEGINS AT 000062 (v1961).  Locations 000060/000061 are reserved
for the KA10 unassigned-instruction trap. On PDP-6, v1962 uses 060 for
vm_pdp6_apr and 061 for mach_kernel_stack_base, cleared by disposable
KINIT after copying KCORE. This reclaims two BSS words. The first 53 words
(000062..000146) are the shared Stage1/runtime block decoder.
On KA10 v1968 moves the APR shadow to 000147 and allocates an even
DF10 command/completion pair at 000150/000151, with link-time checks.
v1969 adds a second pair at 000152/000153. Remaining KCORE starts at
000154. Net fixed cost is four words versus v1967; PDP-6 is unchanged.
See KA10-V1974.MD and the current low-core source/link checks.
KINIT INSTALLS PERMANENT MRES PACKAGES IMMEDIATELY
ABOVE THE FIXED KCORE AREA so KCORE+MRES forms a packed low-memory resident
block.  MINIT code and other KINIT-only material are transient and are
reclaimed after initialization.

## BUILT-IN MODULE PAIRS

`MODULE_TABLE.S` DEFINES THE BUILT-IN MINIT/MRES PAIRS.  KINIT COPIES THE MINIT
TABLE before relocation can overwrite its source, runs the MINIT entries in
last-use order, installs each selected MRES package, applies its relocation
map, and publishes its exported service addresses.

AN MRES PACKAGE CARRIES A COMPACT HEADER, EXPORT OFFSETS, IMAGE WORDS, AND A
RELOCATION MAP.  BOOT MRES EXTENTS BECOME PERMANENT AFTER INSTALLATION and do
not retain their relocation maps because they are pinned.

OPTIONAL PACKAGES SUCH AS BADMAP ARE INSTALLED ONLY WHEN NEEDED.  CLEAN MEDIA
THEREFORE PAYS NO BADMAP MRES COST.

## SERVICE AND PI BINDING

BUILT-IN MODULE SERVICES ARE PUBLISHED THROUGH THE NUMERIC SERVICE TABLE IN
`MODULE.H`.  MINIT patches the required call/jump sites and PI registrations.
The deferred runtime movement reference code supports retargeting fixed
bindings, dynamic bindings and PI handlers. It is not an active runtime
module lifecycle.

## RUNTIME MOVABLE MODULES

The movement/relocation primitives exist as deferred reference code
(`module_runtime_move`). Current production MM compacts process extents;
the runtime module move primitive is not integrated into that path.
General runtime module lifecycle work is deferred until after 1.0.

A FUTURE LOADABLE
MODULE MUST retain its relocation map and needs the full lifecycle:

```TEXT
LOAD -> ALLOCATE -> COPY -> RETAIN RELOCATION MAP -> RELOCATE
     -> RESOLVE/PUBLISH SERVICES -> REFERENCE -> UNLOAD/AUTO-UNLOAD
```

THIS LOADER MUST USE THE EXISTING MM, SERVICE, BINDING, AND PI machinery.  IT
MUST NOT introduce a second DMANIF-style boot manifest or depend on a full MMU.

## MEMORY RULES

The existing permanent-address gates and below-16K fixed resident plus
irreducible-scratch architectural limit remain in force in their defined
profiles. Distinguish fixed KCORE, packaged MRES, actual installed MRES
and live allocations; a package total is not peak resident RAM. The
current fixed KCORE production baseline is approximately 9.5 KW, not an
8K/9K reduction target. Future movable runtime modules would live in
managed core; overlapping relocation must not require a second full image.
See STATUS/SCOPE.MD and DAIMOS TODO.MD for current requirements.
