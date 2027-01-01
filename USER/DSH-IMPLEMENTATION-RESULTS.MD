# DSH: consolidated implementation and measurement reference

DSH.MD and DSH_DESIGN.MD describe the shell contract.
DAIMOS TODO_USERSPACE.MD owns the remaining optimization and acceptance.
The following are dated, scoped results, not release claims.

- V54 private compact implementation: packed tokens and AST, actual-length
  argv/glob records, one-word variable descriptors, counted RUN builder,
  shared short-request scratch and bounded wider allocation. Minimal and
  standard guest probes plus wide RUN and nested SOURCE/function
  qualification total 414/414. V50/V53 provide additional TTY/FG and
  substitution results. Parser differential 156186 inputs, expansion
  differential 126016 cases; no production installation from this result.
- V102 approved compact intermediate: 10233 initial words including
  origin, parser window and 1024-word stack; 356/356 guest probes.
  V103 valid pressure witness: raw BRK12883, rounded VM13312, SP9962;
  exceeds the 12288-word runtime ceiling. V114 private candidate:
  initial10180; repeated V103 raw12208/VM12288 PASS, distinct V111
  raw12497/VM13312 FAIL. These do not establish worst-case fit.
- V90 regular shared stdin repair: consume exactly one command record
  on nonterminal stdin; READ and children may consume later records.
  Preserve EOF/error status and SOURCE's private buffering.
- V93 positional contract: $0 retains shell/script identity; function
  operands use a bounded frame restored on return. Do not restore
  the earlier positional divergence.
- V115-V193 source features are distinct from the private compact
  candidates. V193 on-demand basename-indexed semantic completion
  supports declared option placement and operand classes, literal
  quote/escape prefixes, safe conservative fallback, no command
  execution or executable freshness scan. Missing metadata must not
  block executable admission. Standard private DCS runs 27/27 each,
  native descriptor/bundle/help 12/12, clean media. Current regular
  size gate remains open; see PROJECT-STATE and TODO_USERSPACE.
- Current release policy: minimal GCC initial VM <=12KW (030000
  octal), no standard size gate or separate image ceiling. Retain
  language functionality and the 1024-word stack reserve. Both GCC
  builds passed; minimal initial VM 11711 words, native PDP-6 96KW
  integration 35 probes passed, PS VM 12288 words. No peak VM claim.

- 2026-12-31: READ, external PATH lookup, loop execution and descriptor
  completion retain their interfaces while eliminating eight GCC PDP-6
  register spills. A complete current userland census reports 15 DSH
  spills (62 total). Standard linked shell image decreases eight words
  on PDP-6 GCC and five on KA10 KCC; BSS is unchanged. The PDP-6 minimal
  baseline and candidate pass 24/24 live probes; standard builds pass
  35/35, including descriptor option, option-argument, command and file
  completion. Both pairs shut down to clean D6FS media. Standard initial
  VM requirement is 15776 to 15768 words; observed rounded VM remains
  16384. No calibrated execution-time or release qualification claim.

- 2026-12-31: The postfix worker validator traverses admitted child
  spans using a single root cursor and maintains both bounded budgets
  in one guarded word. GCC PDP-6 recursive stack frames shrink from
  13 to 11 words; DSH retains 14 spills (61 userspace-wide). Executor
  TEXT is unchanged on GCC PDP-6 and decreases three words on KCC
  KA10. The extended parser oracle passes 356362 negative checks per
  profile, and grammar, profile, RUN/EXEC and FD host suites pass.
  Fresh GCC PDP-6 standard and minimal DCS builds pass all 35 and 24
  native probes, respectively, and shut down to clean D6FS media.
  Standard initial VM stays at 15768 words; minimal grows three words
  to 11487. Observed logical VM remains 16384/12288 words respectively;
  peak memory and calibrated timing are not established. KCC was
  compiled but not exercised natively in this scope.

- 2026-12-31: Baseline for continuing spill work is standard-111
  (editor, history and completion enabled). Fresh GCC -Os DSH censuses
  find 20 PDP-6 and 30 KA10 spills, compared with 14 and 23 with history
  disabled. The additional spills are in history matching (four on both
  targets) and disk lookup (two and three respectively). The regular
  admission gate rejects the history-enabled links at 16957 and 17129
  initial VM words respectively; 573 and 745 words over 16KW. The
  cache, exact record and VI history host suites pass. No admission
  limit, stack reserve, or profile default was changed; native history
  qualification remains blocked by memory admission.

- 2026-12-31: GCC PDP-6 standard-111 uses the reusable bounded raw
  SIXBIT libc matcher for both cache and disk history search. The
  matching wrapper frame drops from 13 to one word and has no spills;
  DSH total falls from 20 to 16. The 24-word native library leaf uses
  only volatile byte-pointer cursors and no scratch storage. Linked
  initial VM falls by 15 words to 16942 (558 above the 16KW gate).
  History-off links remain unchanged. The native GCC PDP-6 range
  tests pass under SIMH and AAP, and the history cache, exact record,
  VI and profile host tests pass. The unrelated GCC libc archive link
  is byte-identical. Matched AAP range tests against the portable C
  reference take 21.13% fewer modeled logical ticks; this is not
  full-shell or physical execution time. Native history-enabled
  shell testing and KA10 are not qualified in this scope.

- 2026-12-31: GCC PDP-6 standard-111 shares the packed history
  path and S6REC reader stack storage after OPEN. One designator
  flag replaces the two previously correlated search arguments;
  disk lookup keeps the descriptor in the reader and reuses its
  index after a match. Both remaining history spills are removed
  (14 DSH spills total). Disk frame falls from 62 to 42 words,
  append frame from 71 to 53; BSS is unchanged and initial VM falls
  from 16942 to 16930 words, still 546 above the admission gate.
  Host history cache, exact record, VI (21/21) and profile suites
  pass, including packed path validation, initial and replay seek
  failures, close refusal and literal/designator distinctions.
  No native history-enabled shell or calibrated timing claim;
  KA10 is deferred.

- 2026-12-31: GCC PDP-6 standard-111 pipeline launch uses the native
  private descriptor pair and writes RUN's PID directly into the
  owned child vector. Scoped WAIT visits accepted cancellation children
  before refused children using the exact two masks. Both functions
  now have zero classified spills; stack frames fall from 32 to 27
  and 10 to 8 words. Executor TEXT falls 6608 to 6588, BSS unchanged.
  Fresh 18-unit history-enabled census: eight remaining spills
  (validator four, expanded command dispatch two, snapshot two).
  Initial VM falls to 16910 words (526 over the unchanged 16KW gate);
  history-off standard and minimal are 15748 and 11467 words.
  Existing executor, FD and packed RUN/EXEC host fixtures pass, and
  the scoped WAIT fixture covers all 511 cancellation masks for zero
  through eight children, plus its existing 16 cases per profile.
  PDP-6 GCC 96KW DCS same-profile kernel fixtures with new shell
  overrides pass 39/39 standard history-off and 28/28 minimal probes,
  including three-stage pipelines, last-stage exit status and
  partial launch failure. Both post-HALT D6FS checks are CLEAN.
  No native history-on, fresh kernel, calibrated timing or stack
  high-water qualification; KA10 remains deferred.

- 2027-01-01: GCC PDP-6 standard-111 (history, editor and completion)
  has zero classified register spill slots across 275 functions in all
  18 DSH C compilation units. Eighteen unassigned RTL pseudo-register
  candidates are not realized stack store/reload pairs. The postfix
  validator shares an aggregate record budget, checks exact child
  counts and tail-walks the final child. Expanded command dispatch
  uses native halfword FD/group pairs and restores pipe provenance on
  failure. The snapshot writer serializes shell state and argument/body
  payload in consecutive calls without changing the wire representation;
  its frame falls from nine to six words, payload frame is five,
  expanded dispatch falls from 18 to 16, launch request from 17 to 16.
  The frames are not whole-call-chain bounds.

  The shared EDCORE SIXBIT bulk splice/expansion required by SED is
  linked separately, not into interactive DSH. Its four expansion spills
  are outside DSH; SED is not claimed spill-free. Both SED link and
  EDCORE packed host/exhaustive, KCC and GCC PDP-6 tests pass.
  Native heap declarations in u.h are separated from host headers.
  The initial VM gate remains 16384 words including 1024 stack words;
  history-enabled initial VM is 16959 (575 over), down from the
  17317-word post-SED-merge intermediate but 49 words over the earlier
  16910-word eight-spill result. Standard history-off and minimal build
  at 15797 and 11517 words respectively (49 and 50 above the earlier
  results). Both profiles pass host snapshot, executor, FD, RUN/EXEC,
  scoped WAIT, and parser oracle, including six aggregate budget cases,
  168550 inputs, 48704 relocated subtrees and 356362 negative checks.
  History cache/record/VI and completion host checks pass. Native
  PDP-6 GCC 96KW DCS history-off shell overrides with previously
  qualified same-profile kernels pass 40/40 standard and 29/29 minimal
  probes, both with CLEAN final D6FS checks. Native history-on admission,
  a proved/observed maximum runtime stack and calibrated timing remain
  open. No fresh kernel, KA10, or full-userland spill qualification.
  Evidence: `$TMPDIR/dsh-validator-spills.GjHXIU/qualified`.

- 2027-01-01: DSH now delegates filename-component glob and CASE
  matching to REGSiX's independently linkable raw SIXBIT glob member.
  The existing unquoted '*' and '?' and 32-bit-lane quotation semantics
  are unchanged; history literal matching is unchanged. The full BRE/ERE
  compiler, bitmap executor and captures are deliberately absent from
  DSH. The native implementation has 87 TEXT words (versus 110 for
  the measured portable C implementation), zero DATA/BSS, four saved
  register words, no spill or match workspace; the archive member is
  not selected by SED or GREP. The new SED DXR is byte-identical.
  The GCC PDP-6 standard-111 source census covers 274 C functions plus
  the native matcher, with zero classified register spill slots.
  Initial VM is 16981 words (597 over the unchanged 16KW gate, 22
  above the preceding DSH build); standard history-off is 15819 (+22)
  and minimal is 11546 (+29). The existing stack reserve is unchanged.

  Host REGSiX tests and both DSH executor fixtures pass, including
  1596221 exhaustive small glob cases per profile and mask/range
  boundary controls. Native REGSiX GCC and KCC PDP-6 SIMH tests pass;
  GCC PDP-6 96KW DCS history-off shell overrides pass 44/44 standard
  and 33/33 minimal (four new CASE/glob probes in each); both final
  D6FS checks are CLEAN. KCC PDP-6 standard DSH links, but is not
  live-qualified here. Host grammar, built-in dispatch, FD, RUN/EXEC,
  snapshot, completion and semantic tests pass. On identical mixed
  REGSiX test workloads, PDP-6 AAP logical ticks decrease from
  2520623742 to 2491087652 (-1.1718%) versus the compiled C glob,
  not a full-shell or physical timing result. History-on admission,
  maximum stack and KA10 qualification remain open. Evidence:
  `$TMPDIR/dsh-regsix.0rujE4/asm-final`.

- Current full REGSiX integration: bracket glob/CASE classes, standard
  BRE/ERE REGEX builtin, captures and substitution, and VI BRE history
  searches. The C glob matcher remains independent of the full engine.
  Shared native SIXBIT helpers and SED replacement expansion avoid
  duplicated implementations. Flat GCC standard uses the minimal
  allocator's checked BSS-end marker and the unused space below the
  EXEC stack. KCC and experimental standard overlays retain the reserve.
  Removing 904 BSS words costs 19 image words. Standard-111 falls from
  19187 to 18302 initial VM words, still 1918 over the unchanged gate.
  Its image is 041207 octal against 036000. History-off is 17127,
  standard-000 is 15085 and minimal remains byte-identical at 11711.
  Function sections separately yield 18278 for standard-111. Native
  heap occupancy tests pass 12/12 GCC/KCC PDP-6 SIMH/AAP cells,
  including the small 130-word GCC gap. Standard-000 ran REGEX, glob
  and pipeline probes on the prebuilt 96KW PDP-6 kernel. D6FS was
  CLEAN after HALT. PS sampled 15360 words. Peak VM depends on BRK.
  KCC PDP-6 standard links; full
  live admission has not been qualified. All existing targeted
  DSH host fixtures and new regex cases pass; native REGSiX passes GCC
  and KCC on PDP-6 and KA10. Packed editor and SIXMD decoder/lookup
  fixtures pass on PDP-6 GCC/KCC with the tested emulators. SED and GREP
  build with both PDP-6 compilers. The native SED suite and minimal
  DSH bracket glob/CASE probes pass on the previously qualified 96KW
  PDP-6 kernel, with CLEAN D6FS after HALT. Full standard guest qualification,
  live stack and speed/RAM optimization remain open. No feature removal
  or gate adjustment is authorized by these results.

Original historical documents: local Git ref `archive/documentation-before-v15-20261209` in the
corresponding repository. Browse that snapshot for exact original
reports, provenance, measurements, commands and negative results.

## REGSiX fragment and executor optimization

The compiler checks fragment capacity once, copies class payloads without
relocation, and adjusts packed branch fields directly. The executor shares
bit-cursor advancement. Matched native REGSiX fixture links save 15
initialized words with GCC and 34 with KCC on both PDP-6 and KA10; BSS
is unchanged. Host REGSiX, DSH regex, history/VI and profile checks pass,
as do all four native SIMH REGSiX compiler/CPU combinations. Full-shell
size and calibrated timing were not remeasured.
