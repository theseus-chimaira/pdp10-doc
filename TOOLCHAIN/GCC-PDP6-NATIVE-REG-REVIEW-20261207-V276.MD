## 2026-12-07: PDP-6 GCC original G2 native register masks v276

Review four original dynamic roots 72--75 (*native_qi_reg_load,
*native_qi_reg_store, *native_hi_reg_load, *native_hi_reg_store).
Correct their length attributes to one inline word for identical
hard registers and two otherwise. No emitted sequence change.
Frozen baseline 168 strict cases, 72 excessive lengths; repaired
168/168, all byte-identical printer sequences. 14 grouped guest
cells on both PDP-6 models, 1176 positive checks, four intentional
negative model outcomes, 28 total fresh outcomes. Native QI9
and HI16/18 masks, tied/disjoint AC0/1/14, seven input patterns.
All ACs, SP and neighboring memory checked. Audit reconstructs
images and verifies model logs. Exact attribute table delta,
625 compiled rows unchanged modulo MD line names; previous
64 target profile states retained. Scanned 924 hash-verified
historical annotated outputs: none selects these four roots.
This is not a natural producer or full allocation proof.
Existing conservative RTL timing cost counts a possible copy;
per-context timing and full producer rebind remain open.
Final audit passed; 4 manifests, 3 tools.
Nine original dynamic roots reviewed in bounded domains;
112 not yet reviewed (from 116); 197 original semantic groups
and 104 lowering roots still unreviewed. Continue original G2
queue with byte-memory or related movement roots. No full
historical restart, installation or commit; no new standalone
SUBREG or formal verification project. v261 remains last
integrated qualified compiler; v276 bounded candidate.
Manifest: pdp10-testkit/manifests/PDP6-GCC-NATIVE-REG-BOUNDED-20261207-V276.json.
SHA256: 3e398592e725dbcbfed3174465d277fc1b57545cbb1158afc98de7728fa0340f.
source_complete=false, deployment_ready=false.

### Mechanism and qualification limits

The four UNSPEC_NATIVE_BYTE register forms emit ANDI with the
appropriate low-bit mask and emit MOVE only when the physical
registers differ. The length attribute previously always
reported two words. The new attribute mirrors the existing
REGNO comparison. It does not change RTL expansion, register
allocation, instruction selection or execution timing.

The strict probes construct the four actual register patterns
and exercise the architectural widths 9, 16 and 18. Both target
profiles and both integer ABI variants were checked before the
compiler change. The repaired build emits the same sequences.
Grouped PDP-6 guest tests use independently calculated masked
results and check all registers and surrounding memory.
The original QI/HI register patterns define narrow values;
the test additionally checks the full zero-filled result of
the particular emitted ANDI sequence.

The absence of these root names in the 924 historical v261
annotated outputs is a bounded observation, not proof of
unreachability. Do not claim a fresh natural C rebind from it.
Per-context execution cost and producer reachability remain
residual obligations. No claim about malformed widths outside
the supported architectural modes or global source closure.

Private work: HOME/tmp/gcc-native-reg-v276.ttJ4Epl1.
Compiler SHA256: 2a711f2893fb45125db2ffbd93cc0a4c609fa4124447408352c889e693b3cd9e.
