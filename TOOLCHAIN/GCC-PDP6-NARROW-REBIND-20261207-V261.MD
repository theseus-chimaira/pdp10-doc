## 2026-12-07: PDP-6 GCC narrow repair rebind v261

Private v260 compiler unchanged. Rebuilt 20 archives / 263 members,
72 G3 objects and 300 FP TUs identical. 924 natural C cells:
912 unchanged, 12 packed-record deltas independently linked; 723921
RTL annotations, 924 producer cells / 376 scalar observers, 8 exact
late alternative count deltas. 5832 declarations, 24 injections /
864 witnesses and 96 transaction configurations / 1536 intervals.
39232 strict checks (including rejection controls), 2782 retained
guest outcomes verified, 32 fresh volatile runs / 224 intervals.
2254 natural/runtime/hook forms plus 8 independent index forms;
2 MOVEI forms replace 2 retired forms, 540 exact new timing
samples, repeat identical and 3 negative controls. 544 retained
index samples replayed. 379/379 static witnesses and 86/283
semantic groups current; no additional semantic closure.
197 original groups / 199 paths, 121 dynamic and 104 lowering
roots remain. Live DAS/KCC, broader timing and G6/G7 open.
Two final audits identical. No compiler change, install or commit.
Next: remaining narrow semantic obligations, MOVHI priority and
dynamic loadhi stack/code cost.
Documentation: pdp10-doc/TOOLCHAIN/GCC-PDP6-NARROW-REBIND-20261207-V261.MD.
Manifest: pdp10-testkit/manifests/PDP6-GCC-REBIND-FINAL-20261207-V261.json.
SHA256: a128524325bcd4b095853590a9c7b711cf634efb98832c52a3d557de60651986.
source_complete=false, deployment_ready=false.

### Scope and exact delta

The v260 generic GCC repairs invalidate the old compiler bindings.
The private cc1 has SHA256
05c90a3705e0bdbd63c1807b64fb9b0f06f4f0a4e0733fd4345a03333b971009.
Re-emission restores all previously established bounded evidence.
No new compiler bug was found and no source repair was needed.

The twelve changed assemblies are the packed-record test in the
four architecture/ABI profiles at O0, O2 and Os. Six distinct roots
replace six historical roots (669 current roots). All other natural
assemblies and annotations are byte identical. The eight changed
producer late counts are confined to alternative 0: O2 78 -> 77,
Os 78 -> 79. All other observed fields remain identical.
The two new MOVEI forms have decimal AC/index pairs (1,4) and
(9,3), four linked instances each. Retired forms are MOVEI (1,3)
and direct relocated core AND with AC 9. New form evidence is
bound via NARROW-FORM-DELTA rather than silently extending the
historical form policy. The 540 new samples are bounded by the
observed linked Y fields and selected full-width index contexts;
they are not universal timing closure.

### Reproducibility and limitations

Nine historical printer matrices: 33904 cases. Additional strict
semantic/pointer/carry/div-literal/narrow/width replays bring the
total to 39232 checks including invalid constraints. Rebuilt runtime
and linked-image identities support 2782 retained guest outcomes;
these are not counted as new runs. The 32 fresh volatile guest runs
and 16 observer runs verify 224 marked accesses and 16 lost-read
negative controls. Floating hook check: 16 traces / 384 synthetic
checks using the corrected v225 price oracle.

The initial v116 floating-hook expectation was obsolete; the v225
oracle passed. Initial invocation/path mistakes (old regression work
directory and observer directory spelling) and a Path argument in
the form-delta audit were corrected before qualification. These are
test-harness issues, not new target faults. The final audit binds
47 reports and 22 new test tools, including the final audit itself.
Private work: HOME/tmp/gcc-rebind-v261.pjln2ird. The final manifest
explicitly binds the new form delta and the v260 scalar precision
producer recheck. Retained source drift remains scoped to anchored
historical snapshots; current live DAS and KCC are not qualified.
