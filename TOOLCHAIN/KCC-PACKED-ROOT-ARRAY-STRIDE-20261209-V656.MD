# KCC packed root and array stride corrections V656

2026-12-09. Two actual KCC code generation defects uncovered by the
restored Phase H comparison, without changing the existing workloads.

1. gaddress() in ccgen2.c: a word-aligned packed subaggregate reached
   through an ordinary aggregate must acquire a native 9-bit pointer,
   like a standalone packed object. Do not treat the word address as a
   ready byte pointer. Five families (nested/indirect roots, union
   root/width, and word stride) pass in both PDP6 and base profiles.
2. sizeptobj() in ccsym.c: descend fixed array dimensions and multiply
   their extent by the packed element's Tbytes, in the actual pointer
   units (bits for S=1). This fixes the volatile multidimensional grid.
   The same shared helper serves pointer arithmetic and subtraction.

V650 clean host cross build; 80/128 native71 comparisons pass AAP/SIMH,
all GCC O1 faster. 68 prior passing target objects exact; 12 newly passing
cells. V651 all 12 repaired cells pass KCC noopt on both emulators.
V652 208/208 existing Packed regression cells pass SIMH; V654 six unchanged
fixtures registered in COMPILER_MATRIX.tsv, 24/24 base/native opt/noopt
cells pass. V653 eight rebuilt freestanding archives exact; 27/30 source
or archive files exact, three assembly differences are TLZ immediate
spellings. Runtime files retained. V655 replaces host KCC only with backup
and rollback; 24/24 registered postinstall checks pass. Native DAIMOS phase
binaries and other CPUs not requalified in this pass. S=1 row units are
handled, but no dedicated new S=1 row fixture was added.

KCC source commit: 4d3a4a0cf72f0b2c4abf1013fbfb6a3a7321b0be. Not pushed.

## Phase H comparison

80/80 executable comparisons favor GCC O1. Model-time reduction
1.20 to 77.56 percent, median 45.73 percent. GCC resident image smaller
in 62, larger in 18. Four families have <=15 percent time wins (eight
cells), diagnostic only. 44 compile gaps and four remaining sizeof
layout failures, 128 raw72 not comparable. The member packed/aligned
layout questions and unexplained stack-narrow-array exits remain open;
unsupported GNU extensions are not automatically compiler bugs.
No workload changes or KCC feature expansion. No Phase H completion.

Manifest PDP6-GCC-PHASE-H-KCC-PACKED-FIXES-20261209-V656.json
SHA256 7118029fe31de2875a686a812d710492b3f931eff7bda6048ab5baeb0b239cc3.
