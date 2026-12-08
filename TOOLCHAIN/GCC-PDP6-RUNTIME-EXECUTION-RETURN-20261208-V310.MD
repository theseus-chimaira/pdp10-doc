# GCC PDP-6 direct runtime execution and divider return sequence v310

Rebind the 190 integer and 112 floating direct helper groups from
v167/v168 on the private v301 prefix. Verify the original sources,
root objects, images, maps, expected model results, provider choices
and current archive identities. Independently resolve both archive
sets. 284 complete images and maps remain identical; retain their
568 successful model outcomes (50088 helper calls). Eighteen images
select the changed native71 divider member, including the two
transitive __mulvdi3 cases. Rebuild, independently link and run
all 18 on AAP and SIMH. All 36 runs and 3616 helper calls pass.
The historical integer input vectors and preservation checks are
unchanged; 38 expected unsigned result words acquire their
canonical low-limb sign copy. The initial audit omitted the
transitive checked multiply dependency and the additional signed
FP36 provider archive; use the original provider selection recipes.
No new target failure. This does not close all optional runtime
or G3 qualification contexts.

Bind the two-word TLNE 1,0400000 / TLO 2,0400000 sequence to
both actual archive members, new TEXT offsets 5 and 19; the
prior signed return sequence at offset 81 moves to 85. Test
750 independent high/low input pairs, with a clear redundant
low sign bit as produced by the unsigned division core. Verify
all 16 ACs, unchanged instruction words, exact next PCs, and
all 2613 ordered requests. Both control paths pass: 379 skips
and 371 executions of TLO. Under the existing private
noninterleaved core bank and fast-AC timing model, the first
instruction costs 4630 ticks; the next fetch would accept at
4630+250, but the original core fetch occupies the bank until
4950. Derive a 70-tick wait before the second instruction.
The second interval is therefore 5150+70=5220 ticks, with
9850 total ticks for both instructions and 4630 for the skip.
1121 exact intervals, repeat byte-identical. Omitted, duplicate,
reordered request and modified-tick controls reject. These are
modeled sequence prices for the stated starting bank state,
not whole-helper time or hardware-calibrated latency.

Remove superseded attempts and the pilot once corrected reports
pass: nine entries, 1021 files, 10213836 logical bytes. Keep only
successful reports and needed replay dependencies. Three manual
test entries registered; 36 existing ownership issues unchanged.
No compiler/runtime source change, installation, commit, or
KA10 work. Remaining affected G3/optional runtime contexts,
range sequence request/cost joins and the unfinished v300
coverage queue precede G6/G7.

Manifest PDP6-GCC-RUNTIME-EXECUTION-RETURN-20261208-V310.json.
SHA256 b1338a053eed94f756fb000e74f896ef9fa0846e965a216bfd684259742fa78e.
source_complete=false, deployment_ready=false.
