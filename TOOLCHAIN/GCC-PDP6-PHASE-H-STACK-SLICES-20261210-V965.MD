# PDP-6 GCC Phase H: proven native stack slices V965

2026-12-10. V957 rebases V923 on V952. Bounded local RTL proof
recovers native HI (16/18) and QI (9, stable frame only) stores;
fixed virtual frame addresses avoid reconstructing byte pointers.
Fresh physical MEM retains volatility and conservative aliasing.
The bounded unsigned comparison recovery feeds existing loop
reversal, not an additional counter. Os postreload zero-extending
frame-to-word copies use LDB and share the existing literal. V955
did not match the pre-reload memory destination; V956 general
extraction saved 16 additional summed words but increased time in
12 Os cells. V957 scopes the lowering to complete memory copies.

V957 H: 912 exact,18 reused,94 fresh PASS;112 smaller and faster,
12 lower stack, -1580 summed resident words, no absolute regression
or new relative deficits. Ranks O1 256/0/0, O2 94/12/150,
Os 208/30/18 unchanged. Addressed-stack 699->622 O1,698->617 O2,
647->615 Os; O2 2867063->2138143 ticks, Os 2138835 ticks,
stack unchanged67. All80 native71 GCC O1 faster than KCC,77 smaller;
Os smaller80/80. KCC remains unchanged.

V958 clean build1024/1024 exact V957 objects. V960 324 G assemblies
exact,118 more object-identical,20 changed; V961 40 guest PASS.
V962 14 physical request profiles,224 intervals PASS with existing
V202/V206 oracles. V959 new signed/unsigned stack, neighbor and
loop-boundary fixture:32 candidate and32 clean-build guest PASS.
Prior three fixtures96 clean-build guest PASS;1984 observed
intervals/3400 requests PASS;4 actual counter spills retained.
V963 installs only cc1,112 changed objects exact postinstall,
freestanding selector PASS. V964 new fixture32 installed guest PASS
and8 registered SIMH PASS. Runtime and ABI unchanged.

Commit a37871430324b19b42e652fc1ae46c6df16eece3, not pushed.
cc1 SHA256 b81d8cde4e7f3f8df40d44ee026416ab8cb4fd0dbf0981eb56c6d53324a3fcd9.
Manifest PDP6-GCC-PHASE-H-STACK-SLICES-20261210-V965.json SHA256 450a61125b76d942b4a38351f2a28306d3fa220bed11fc388ac6a6360fcec93f.
