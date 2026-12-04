# Repository and native-bootstrap source consolidation v51

All fifteen repositories in HOME/git were inventoried, including their
local branches, linked worktrees and upstream branch tips. The three
KA10 v2 branches in daimos-tools, pdp10-testkit and pdp10-doc were
already incorporated by the later integrated timing implementation.
The original branch commits are now reachable from main through
explicit ancestry merges retaining the newer main tree exactly.
The clean linked worktrees and merged local branch names were removed.
The detached DAS worktree at f936461 contained a patch byte-identical
to the already committed ABI patch 13e6895; it was removed after
verifying that commit is an ancestor of main. The duplicate patch and
pre-consolidation dirty changes are backed up in
HOME/tmp/repo-consolidate-v51.iz6B5jNA.

## Useful pending source work retained

| Repository | Commit | Scope |
| --- | --- | --- |
| das | c48ba8e | Native private filenames, literal buffer, object size checks |
| kcc | a4d8d2b | Assignment-result correctness, split phases, parser and bootstrap graph |
| DAIMOS | bbfe0875 | Native bootstrap fixes, PI stack ownership, D6FS allocation, native DLINK, MAKE and DSH; open Gen2 gate |
| daimos-testkit | 05bab80 | Updated layout fixtures, regression sources and versioned recovery diagnostics |
| pdp10-doc | 971fc59 | Previously pending component documentation |
| daimos-tools | dc90ab1 | KA10 branch ancestry consolidation |
| pdp10-testkit | 8cc31f39 | KA10 test branch ancestry consolidation |
| pdp10-doc | 4efe98a | KA10 documentation ancestry consolidation |

The 74 formerly untracked testkit files are text source or fixtures,
not generated guest images or build products. Shell and Python source
syntax checks pass. Distinct versioned recovery scripts were preserved
because they reproduce different failure and recovery states; no exact
duplicates were found. Their inclusion is not a claim that every
historical recovery script has been freshly executed.

## Fresh focused verification

- KA10 v2 timing suite: six guest configurations PASS.
- DAS literal lookup preserves all queued output words; old alias
  mutant rejected.
- D6FS selector: PDP-6 and KA10 PASS.
- Source-built formatter: default, 64 and 2048 FCB reservations and
  malformed input rejection PASS.
- Native filename boundary and continuation checks PASS.
- Fresh hosted KCC build; four assignment-result execution cases PASS.
- Native phase graph: 53 ordered modules and phase definitions PASS.
  The checker had retained the old long chain filenames; assertions
  now verify CHAIN-GEN-V67C and CHAIN-PARSE-V63Y and their source.

No new full compiler sweep or production/native guest installation.
The DAIMOS/KCC work is a coordinated source checkpoint, not a completed
native self-hosting release. The second-generation gate was incorrectly recorded as open at v51.
The recovered Dec 3 report establishes 169/169 PASS; v53 verifies the
six committed KCC C sources against the frozen Gen2 inputs. See
DAIMOS/PROJECT-STATE.MD for the corrected status. The installed v48/v49 GCC and subsequent
v50 emulator qualification remain separately scoped.

All seven changed repositories were pushed normally without history
rewriting. Direct ls-remote verification confirmed a single remote
branch matching the local HEAD in every repository. Existing canonical
main/master names are retained; all fifteen have one clean worktree,
one local branch and no unpushed or incoming commits. No unique
source changes were discarded on an uncertain stale classification.

Evidence and rollback patches: HOME/tmp/repo-consolidate-v51.iz6B5jNA,
including final-local-v51.tsv, verified-remote-v51.tsv, push logs and
focused test logs.
