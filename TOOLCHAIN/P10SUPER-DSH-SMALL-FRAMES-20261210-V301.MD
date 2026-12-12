# DSH V301: C-first and shared small frames

User directs that further DSH work should not accumulate handwritten
application assembly. Prefer C structural changes and automatic compiler/
linker optimization; reusable native library/runtime leaves only when
justified. KCORE and the existing stack/resource contract unchanged.
V301 is private research on exact V300 retuned inputs, not integration.

## Small frames

Extend the existing V300 closed compiler-source experiment without
modifying any DSH application source. Paired pure PUSH frames: 18
matched two-register entry/exit pairs,14 three-register pairs,13
one-register exits. Retain the single PUSH entries. The entry helpers
use JSP AC7 and execute the original pushes in original order; exit
uses JRST into shared fallthrough POP sequences. Fixed-slot pairs:
6 two-register,8 three-register. Use the same full-word SP adjustment
and original offsets; shared entry/exit helpers use volatile AC0/6/7.
All shapes preserve stack geometry and existing four-register calling
ABI. Match contiguous instructions and safe predecessor, no arbitrary
interior entry, inline ASM, asynchronous intermediate register-state
contract or code-address arithmetic. No general compiler proof or new
verification scheme; existing Policy remains the future integration gate.

| Image | Words | BSS | Initial VM | Reserve |
| --- | ---: | ---: | ---: | ---: |
| V300 exact |10763|1508|13311|1295|
| V301 PUSH |10644|1508|13192|1295|
| V301 fixed |10726|1508|13274|1295|
| V301 combined |10607|1508|13155|1295|
| V301 retune |10607|1664|13311|1451|

Gross195 instruction words (105 sites),35 helper TEXT words;
actual net156 vs V300 including literal/strip/fold costs. PUSH helper11,
fixed24; gains119 and37 respectively. Fold plan25/53 to23/46.
Retuned heap is a private generated copy with only reserve constant
changed. All five images reproduced byte-identically by frozen replay.
No handwritten assembly added to DSH source tree.

Reuse V132 sentinel caller, Os/O2 original fixture (pure1/2/3 and
fixed2/3 shapes), original/shared on SIMH/AAP8/8 PASS; independent
registered rerun also8/8 PASS. AAP whole-fixture steps151->158 (Os),
155->172 (O2); no whole-shell timing claim. Testkit94fad48.
Existing V277/V244 observer and V245 independent distinct/repeated
pressure both11 PASS at reserve1451: BRK13669/live357/VM14336/
SP13020,879 heap returns each, no invalid diagnostics. Raw peak159
below V300,665 below V287; remaining1381 raw words to12KW,357 to13KW.
Actual assigned VM still14KW. No full release/physical qualification.

## C-side exploration

Exact V299 executor6566 TEXT, DATA5/BSS17 control byte-identical.
Four alternate builtin metadata layouts: packed4 6600 TEXT, packed3
6604, tagged short keys6601, compact suffix table6586. All rejected on
size; not runtime-qualified. Preserve current C lookup and snapshot
metadata. V300 peak trace shows successful in-place argv expansion
32->288 words in16-word steps; no duplicate old/new argv buffer at
that peak. The prior suggestion to avoid this specific realloc-copy
peak is not supported. Investigate actual live record representations
and lifetime overlap; repeated/distinct values must both benefit.

## Identity

Research scripts, input hashes, candidate/site/pressure data and
SQLite tables in daimos-tools/research/p10super-v301/.
V301 retuned DXR SHA256
f8a28ee67b45924aa78e6a90b53511a4fa2f6ab37e05295a3bfffba09ab4412c.
Testkit tests/validation/daimos-dsh-small-frames-20261210-v301.sh.
Evidence HOME/tmp/p10super-dsh-c-20261210-v301.9gTZi0 and
HOME/tmp/dsh-small-frames-v301.XHROnq. No install or production,
compiler/assembler/kernel source change. Next C-side larger code
factoring and payload representations; automatic sequence compression
only in toolchain, not further application assembly.
