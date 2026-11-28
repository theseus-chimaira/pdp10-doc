# KCC v62f: bootstrap output prototypes

KCC 2b4e230, pdp10-testkit 93509d11; based on KCC v62d and
v62e simulator/testkit state. Correct the read-only text parameters of
fprintf, printf, fputs and puts in self/include/stdio.h and the matching
runtime/daimos-bootstrap.c definitions. No calling convention or
formatter logic changes. The compiler's previous rejection of the
incompatible prototype in stdio-opt-3.c was correct.

## Verification

Registered test kcc-stdio-prototypes-v62f: 256 accept/reject checks,
four CPUs, C89/C99/GNU89/GNU99, optimized and unoptimized; the baseline
fails at the first correct fprintf redeclaration. The candidate and
installed header both pass all 256. Existing freestanding formatter
v59u passes eight guest runs and the archive extraction/negative link
checks both before and after header installation. This exercises the
freestanding formatter, not the native bootstrap runtime.

Historical exact replay of all 1042 cells: 892 pass, 82 compile_fail,
2 link_fail, 66 run_fail. The previous replay had 84 compile_fail and
66 run_fail. Only two failure statuses change, both stdio-opt-3.c,
PDP-6 opt/noopt. The first unresolved link symbol is stdout; the GNU
__builtin_fprintf is also not implemented. No original tests or matrix
selection policies changed. New compile remainder and compile-to-link
transition manifests in testkit v62f. Runtime remainder v62e unchanged
(not rerun in this increment).

## Native footprint

Cross-compile and assemble both source revisions with the installed
v62d compiler and the same DAIMOS headers. Eight configurations:

| CPU | Opt before/after | Noopt before/after |
| --- | ---: | ---: |
| PDP-6 | 1936/1937 | 3406/3407 |
| KA10 | 1843/1844 | 3305/3306 |
| KI10 | 1836/1837 | 3304/3305 |
| KS10 | 1723/1724 | 3161/3162 |

All data=18, BSS=708 words, same symbol and relocation counts.
PDP-6 optimized assembly differs by one ANDI 3,0777 after LDB in
fputs. Investigate representation-neutral casts in guintwiden
separately; do not change runtime code to hide the extra instruction.
No native guest execution, linked phase rebuild or peak RAM measurement.
Initial baseline cross-compile in prior inspection used incomplete
include paths; corrected to the native.mk include inventory.

Scope is the four output functions defined by the KCC bootstrap.
fopen, fscanf and vprintf qualifiers, the separate DAIMOS libc API,
hosted stdio support and GNU builtin lowering remain outside this fix.
No DAIMOS source changes.

## Installation

Evidence: HOME/tmp/kcc-stdio-prototypes-v62f.ZDsuTt.
Header-only install-v62f/local.tar.gz installed in PDP10_PREFIX;
previous header saved in install-v62f/previous/stdio.h. Installed
header byte-identical to source; native phase images and hosted KCC
executable unchanged. SHA256:

- stdio.h: ee83c0bf5e9751d55992a6fcf5b237986d8f8c8a2480514c4428f1ef8d055a33
- local.tar.gz: 9bc45d04f8219616d0bb28ce4f1161e186f8f389606bb232ff13171de0a33b08
