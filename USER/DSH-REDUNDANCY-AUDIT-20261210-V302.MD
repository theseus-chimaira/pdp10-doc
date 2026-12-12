# DSH redundancy audit V302

Read-only audit of current V301 experimental minimal image and V299
source commit603ebc8e. User prefers C and automatic toolchain size
optimization. No feature removal, code change or new verifier.

## Existing reachability census

Reused V222 diagnostic on all32 retained V301 objects, with exact
DAS marker reassembly; two link-discarded objects contain50 TEXT
words. Retained raw TEXT10643/DATA6/BSS1664. 3468 relocations,134
definitions,496 grouped regions,128 distinct public TEXT addresses.
Entry-only closure496/496, all32 objects; zero unresolved/outside
relocations. Only _start lacks exact incoming relocation. Four
same-address aliases already share code. Conservative grouped
reachability is not instruction-level liveness. No newly established
removable function. Evidence HOME/tmp/dsh-bloat-audit-20261210-v302.wkE9RD.

## Resident structural candidates (not measured savings)

- Worker transport: two paths (RUN snapshot -P140 and streamed IR
  -IR62). Snapshot producer198, receiver175, unpack81, background
  launch72, validator check200 raw TEXT spans in current V301.
  Shared logical record admission/ownership may reduce duplication;
  distinct inherited-state semantics, atomic192-word RUN and larger
  streamed IR limits must remain. Validator is required; do not strip.
  Receiver-only specialization requires total resident/worker cost.
- Fresh job wait72 and published-job wait105 have common state updates
  and TTY restoration, but V210 already shares event engine; V237
  generic lifecycle factoring was larger. Target smaller equivalent
  transitions only; preserve exact/group wait and STOP/CONT behavior.
- Variable/alias import vs builtin assignment: duplicated allocation
  and publication patterns. Examine simple reusable counted-record
  primitives; EXPORT without '=' currently copies existing value to
  scratch and calls normal assignment. Preserve hidden locals, OPTIND
  reset and documented allocation-failure/replacement semantics.
- Command preparation: expand/alias/glob/argv stages keep multiple
  representations. V301 trace already disproved duplicate realloc
  buffer at observed pressure peak; examine true live payload instead.
  Token header includes lexical metadata, so cannot blindly borrow
  it as a plain counted argument. Earlier V225/V226/V279 alternatives
  lost size; avoid repeating them.
- Startup classify/apply/prepare are 100/38/23 raw TEXT spans. An
  overlay-friendly boundary remains resident in monolithic build.
  Compare a compact monolithic C path without breaking classify-before-
  allocation and standard/overlay behavior. No savings measured.
- Old worker headers v141/v147 (524 source lines) not referenced by
  current production build. Old AST parser dsh_parse.c (718 lines)
  absent from minimal link, still present in boot source manifest;
  inspect test/oracle dependencies before any retirement. These are
  maintenance candidates, not current RAM savings. Preserve C reference
  implementations of native leaves and standard-only code.

Prior V212 general operations interpreter, V237 common lifecycle and
V301 compact metadata layouts lost size. Prefer narrow C simplification
and measured net DXR/BRK savings over new framework. All span counts
are pre-fold, may include data; neither additive nor removable totals.
No code or behavior changed; no new native run needed for this audit.
