# Cross-repository obsolete-component cleanup v328

Continuation of v327. Nine more tracked files removed.

DAIMOS e22ef20b:
- Retire the unused v1452 experimental block decoder VFS adapter,
  header and fixed core include. Production KCORE and the five PDP-6
  bootloaders select v1458. The only remaining v1452 symbol references
  in active tests are negative checks against linking an obsolete core.
- Remove the rejected historical DSH fold patch and its dedicated
  whitespace attribute. Preserve the recovery location in Git history;
  update the historical branch audit rather than keeping a second patch.

Daimos-testkit 31e83e7:
- Remove the v1697 forwarding entry point. The real PI6-only v39 test
  replaces its historical global-PI model.
- Remove native KCC resume-build v1/v2 and resume-media v2. The v3
  resume path seeds clean media rather than reusing a halted filesystem,
  selects the corrected MAKE image, and supports the optional KIR replay.
  Keep media v3 and v4 because they have distinct live callers. The
  retained resume scripts were syntax checked, not subjected to another
  complete native self-hosting run.

Fresh default-GCC KCORE build PASS. Fixed decoder at octal 000062,
53 words, VFS 001246, buffer 001314, low boundary 025501. All five
negative map controls reject, including a duplicate v1452 decoder.
Current MM PI6 test PASS, including typed refusals, pin race, descriptor
shift, PI restoration and rejection of all three unsafe mutants.

The three GCC stdio archive builders remain required by build.sh:
independent v1, shared v2/DAIMOS console and optional full D-format v3.
They are not obsolete merely because they have different version IDs.
The broader duplicate-runner scan identified MonitorFS and rename
fixtures with different oracles; no deletion solely by filename or
normalized shell content. No full semantic dead-code proof. Preserve
concurrent DSH/DAS work and Phase G replay dependencies. No compiler
or installation change, no KA10 work.

Evidence: HOME/tmp/pdp10-obsolete-cleanup-v328.czaY8Zd0.
