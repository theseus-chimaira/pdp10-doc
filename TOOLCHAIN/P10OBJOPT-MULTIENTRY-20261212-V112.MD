# P10OBJOPT multi-entry V112

2026-12-12. V111 reference replay byte-identical. V98 push2/push3
argument-copy helper families on eight exact-bound named compiler
functions, plus separately duplicated POP2 AC4 return body at five
reviewed sites. Eight coherent masks linked and scored with V80.
Both prologue families save five linked words (10482->10477); POP2
loses one existing fold and adds no net gain, reject. BSS83 unchanged.
Prologue variant crosses PURE sector boundary 10496->10368, retained
suffix at 12KW increases1792->1920. Direct helper tests PDP-6/KA10
2/2 PASS; frozen V385 profile56/56 PASS, CLEAN, PS12288.
Separate V92 first R023 comparison replay through V102 generator,
exact reviewed source/object pair. Image10481, BSS83, fold46 raw,
PURE skip10496. Six words saved relative V385 without changing the
sector geometry. Actual reference/candidate comparison tests on both
CPUs4/4 PASS, full profile56/56 PASS, CLEAN, PS12288. Prefer this
variant under retained-RAM priority, retain smaller prologue candidate
for separate evaluation. No depth/swap/physical-peak/timing proof,
no new Policy/verifier, compiler or production change or commit.
