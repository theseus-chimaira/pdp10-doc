# GCC-built native KCC v67g feasibility and 64K budget (2026-12-01)

## Provenance and builds

KCC 05dfc9d (v67f), GCC 3efe6c29 (installed cc1 from fb6aba46),
DAS 0be5de8, DAIMOS 25d7012c host linker and libc,
daimos-tools b42046d, testkit a6070183. The latest released tools
and KCC-built native bootstrap are installed in PDP10_PREFIX.
The integrated dlink/darc/objdump are retained for DOBJ2 support;
the independent emulator runner remains installed. The dirty
DAIMOS source checkout was not modified; a remote-tip archive
provided libc and host linker sources.

The GCC experiment is a separate source snapshot with adapted
native word/float layout predicates, GCC va_list and external
overflow-flag check. It uses the same native worker/phase layout
as the KCC build, not a hosted LP64 build. Flags for each mode:
-std=gnu99 -Os (or -O2) -march=pdp6 -mcpu=pdp6 -ffreestanding
-fno-strict-aliasing -funsigned-char. Both DAIMOS libc and KCC
translation units use the selected GCC mode. libgcc is identical
to the installed archive. No experimental GCC-built native image
is installed.

GCC -O2 originally failed in cindfiles with final_scan_insn
constraints. GDB hardware watchpoint proved *SOJA passed its
source-register operand 1 to pdp10_remove_unnecessary_label,
which decremented storage in the shared register RTL, changing
REG to VALUE. The correct branch label is operand 2. A staged
GCC fix selects operand 2 and rejects non-label callers in the
label-release macro. Original reduced source fails on installed
GCC, succeeds on staged GCC; 8/8 compile+assemble cases pass
(PDP6/KA10/KI10/KS10, -Os/-O2). Both complete staged compiler
builds link, all five DXRs in each build pass dxrcheck. The
instrumented current linker reproduces every DXR byte-for-byte.

The GCC correction is committed as d3e0d6a0; the focused regression
is committed in testkit 0a8e6c46. The exact staged corrected cc1
was installed and the installed driver passed all eight regression cases.
The GCC adaptation experiment is not committed or installed. No full GCC regression sweep was performed. Native
compiler execution and earlier v65c stream failures have not
been retested. Link success does not establish a working native
compiler or on-target self-bootstrap.

## Measured native image sections, decimal 36-bit words

| Build | Phase | TEXT | DATA | BSS | Static |
|---|---|---:|---:|---:|---:|
| KCC -O | KCC/KCPP | 33355 | 803 | 3137 | 37295 |
| KCC -O | KPARSE | 54754 | 753 | 767 | 56274 |
| KCC -O | KGEN | 54640 | 588 | 1063 | 56291 |
| KCC -O | KOPT | 25409 | 765 | 3805 | 29979 |
| GCC -Os | KCC/KCPP | 25042 | 764 | 3176 | 28982 |
| GCC -Os | KPARSE | 41749 | 730 | 816 | 43295 |
| GCC -Os | KGEN | 41120 | 577 | 1074 | 42771 |
| GCC -Os | KOPT | 19694 | 753 | 3817 | 24264 |
| GCC -O2 | KCC/KCPP | 25793 | 764 | 3176 | 29733 |
| GCC -O2 | KPARSE | 42554 | 730 | 816 | 44100 |
| GCC -O2 | KGEN | 41994 | 577 | 1074 | 43645 |
| GCC -O2 | KOPT | 20049 | 753 | 3817 | 24619 |

Combined distinct static sizes: KCC 179839; GCC -Os 139312
(-40527, 22.54%); GCC -O2 142097 (-37742, 20.99%).
The KCC baseline has 12 fewer text words per phase than v67f
due to the changed build inputs. KCC and KCPP are identical
aliases in each build. -Os is smaller by 2785 words overall.

## 64K physical, 16K resident kernel, one active compiler

Assume 65536 physical words, exactly 16384 resident OS words,
no other resident users and swap for inactive processes.
exec_load.s adds octal 02020 (1040 decimal) for user origin
and reserved stack, vm_space_create aligns to 1024 words.
The u-area alone is 0410 octal (264 decimal); additional
resident modules, MM allocations, I/O, shell/INIT u-areas
and arena alignment consume some of the theoretical remainder.

| GCC mode | Phase | Initial allocation (words) | Upper bound remaining (words) |
|---|---|---:|---:|
| -Os | KCC/KCPP | 30720 | 18432 |
| -Os | KPARSE | 45056 | 4096 |
| -Os | KGEN | 44032 | 5120 |
| -Os | KOPT | 25600 | 23552 |
| -O2 | KCC/KCPP | 30720 | 18432 |
| -O2 | KPARSE | 46080 | 3072 |
| -O2 | KGEN | 45056 | 4096 |
| -O2 | KOPT | 25600 | 23552 |

These are upper bounds before separately allocated u-areas
and other resident overhead, not guaranteed BRK capacities.
For example, one separate 264-word u-area already reduces
the -Os parser remainder below 4K. In 1K allocation units
the best case with that overhead is 3K, generator 4K.
The KCC-built parser/generator require 56K initial allocation
and cannot fit within the 48K remaining after the kernel.

PDP6 VM uses contiguous extents and process-level swap, not
demand paging. Swap can remove inactive processes and support
low-memory EXEC handoffs; it cannot spill arbitrary pages of
the running compiler's heap. KCC's split-stream/EXEC chain is
therefore essential. A swap device does not guarantee a
large source graph fits. The existing 1023-case fixture needs
a 28K-class node graph under KCC, far beyond this budget.
GCC structure layout and live allocation high-water need
separate measurement; no exact maximum C function size can be
inferred from static size alone.

Small compilation units are plausible with -Os, a genuinely
16K resident OS and low-memory EXEC. General native compilation
and self-compilation are not yet demonstrated. First verify
native KPT/KIR/KPCODE pipeline on a larger guest; then repeat
on actual 64K with stack/BRK/arena instrumentation, increasing
input complexity. Address remaining active-phase memory via
per-function allocation lifetimes, compact graphs and streaming,
rather than treating whole-process swap as virtual memory.

Evidence: HOME/tmp/kcc-gcc-bootstrap-v67g.oEx7GK. Initial
and fixed build logs, measured DXRs/maps, ice-v67g/watch-v67g.log,
reduced-v67g.c, soja-regression-v67g.log. Staged GCC source edits are retained in the committed correction;
GCC experiment src-v67g. The
reduced regression is registered in PDP10-testkit.
