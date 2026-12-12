# PDP-6 GCC Phase H: spilled doloop counter V918

2026-12-10. V915 isolates the backend correctness fix discovered by
V912 loop analysis. The old register-only doloop_end cannot reload a
spilled counter across a taken branch (find_reloads ICE). Admit an
in-memory counter and emit SOSL followed by JRST; register SOJGE
unchanged. Length is one or two words respectively. No ABI/runtime
or benchmark source change.

V911 known-native halfword store: addressed-stack-parm O1 699->625
resident words versus KCC650; O2 698->624, Os647->624. Twelve changed
cells pass both models, but four new strict O2/Os ties. V912 recognizes
constant unsigned unit-stride loops after sign-bit bias; O2 620 words,
2147885 ticks versus 2867063. Full H: 820 exact, 178 fresh PASS,
20 reused PASS, six ICEs; four size, twelve time and sixteen stack
regressions among passing cells. V913 malformed SOSL operand printing
was corrected in V914. All20 targeted V914 cells pass both models,
including six former ICEs; the combined optimization still has
regressions and is not promoted. Preserve all trials for further work.

V915 clean isolated build; V916 1024 H exact, 450 G assembly exact
and12 G object-identical; all runtime archive hashes unchanged.
V917 installs only cc1; sixteen postinstall exact objects and existing
freestanding selector PASS. No separate forced-spill guest case on
isolated V915 or other CPU requalification. H ranks and KCC inventory
unchanged. Phase H remains open.

Commit b5f6f77947d5df4eff5e74a2a8af6ee484c16b95, not pushed.
cc1 SHA256 a0e77a02ea5d2daf16e1ad2c7b6772c7b30deb8d28c99a855042d1e3b44a06ae.
Manifest PDP6-GCC-PHASE-H-DOLOOP-SPILL-20261210-V918.json SHA256 62aa2f6ccc820a6604a46afa09cb74026a9a6cfa446403b43d48b9ca8cf08e13.
