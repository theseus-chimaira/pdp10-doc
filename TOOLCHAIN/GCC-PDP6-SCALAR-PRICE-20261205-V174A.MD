# GCC PDP-6 direct scalar store pricing (G5a3a, v174a)

## Finding and repair

The actual v172a cc1 recognizer accepts direct-symbol scalar
QI MOVEM, scalar HI HRRM, and HI-to-SI zero-extending HRRZM
stores, but both Type 166 cost hooks return unknown. Ordinary
SI/SF MOVEM is already priced correctly. The synthetic direct
SIGN_EXTEND HI-to-SI store does not recognize; no new price
is assigned to that shape.

Add one shared bounded helper pdp10_pdp6_scalar_store_ticks_v174
to pdp10.c, consumed by the expression SET cost and complete
combine-pattern cost hooks. Require a direct SYMBOL_REF,
no destination side effects, matching scalar narrow register
mode and existing scalar/memory predicate for QI/HI. For HRRZM
require an ordinary aligned SI destination accepted by the
existing pattern-memory guard and a HI register operand.
Reuse existing PDP6_STORE_CORE and PDP6_HALF_STORE_CORE,
rather than adding another price table. Do not change the
general scalar predicate or MD templates. Unsupported cases
fall through to their previous paths.

| Recognized template | Nominal ticks | GCC cost units |
|---|---:|---:|
| MOVEM scalar QI | 5650 | 6 |
| HRRM scalar HI | 8216 | 8 |
| HRRZM zero extension HI to SI | 8216 | 8 |

Independent Type 166 word model and 62496 existing sample
rows revalidated. These are nominal fast-AC, single-bank
core-target model estimates, not physical hardware measurements.
HRRZM defines the full word; HRRM preserves its left half.
The 8216-tick model includes the halfword destination cycle.

## Qualification

444 synthetic recognition and cost probes per compiler,
74 per profile, two integer ABIs, PDP-6 O2, PDP-6 Os and
base O2. Six old unknown prices become exact explicit prices
in both hooks; remaining 438 records unchanged, including
recognition and scalar predicate results. Base and Os do not
activate the Type 166 hooks. Metadata probes do not establish
natural compiler reachability or general predicate correctness.

104 current compiler regression configurations, 208 AAP/SIMH
guest results pass. All 104 assembly, object, image and map
identities match v172a. All 20 runtime archives and all 263
member instances independently source-rebuilt byte-identically.
72 G3 compiler objects match v173 exactly; regenerated MD
inventory 568 definitions, 563 generated rows, 64 profile
states and six generated table hashes unchanged. The only MD
inventory identity changes are backend source and cc1 hashes.

Two audit-only passes reproduce each cost, semantic and G3
rebase report. Initial v174 was an audit, not a production
change. The baseline runner requires the pre-change backend
source identity and old private compiler; its recorded result
is retained, not replayed against the modified source tree.

No measured speed or RAM improvement in the observed corpus.
General scalar MEM metadata, source-expression and frame
fallback semantics remain open, as do the other standalone
store shapes, indexed/indirect pricing, alias/interference,
pair operands and exceptional RTL. G2 parent and G5-G7 open.
No production install/commit, no full historical guest replay.
DAS size deferred. source_complete=false, deployment_ready=false.

Private candidate:
  HOME/tmp/gcc-task-g5-store-price-v174.Cq0jVXly/prefix-v174a
Old backend preserved as pdp10-before-v174.c in the same work
root. Old compiler remains prefix-v172a.
Final manifest: PDP6-GCC-SCALAR-PRICE-FINAL-20261205-V174A.json.
SHA256: 5135e05614b4f3fabe02de990887b8ba66965f280bd97e46c1cb6ed86e7092c3.
