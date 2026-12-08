# GCC PDP-6 scalar and address coverage v315

Continue the original v300 dynamic coverage queue on unchanged
private v301. Exercise codes 208 (*extendqisi2_reg), 213
(pdp10_pointer_integer), 216 (truncsi), 366 (MOVEI) and 411
(ADJSP_noKL10up_const). Four base/PDP-6 native71/raw72
profiles, 179 actual recognized and printed rows per profile.
All 716 accepted; no rejected rows or default length deviations.

Cover sign extension of the native high 9-bit register fragment,
tied and disjoint pointer representation transfers, all 35
nontrivial truncation widths, direct and indexed effective
addresses, and signed 18-bit constant stack adjustments.
Include synthetic AC0 contexts and SP adjustment with saved
stack restoration. Stack adjustment vectors keep the address
half within its range; no address-half wrap qualification.
Independent word arithmetic oracles check all sixteen ACs.

358 positive and ten intended negative guest groups executed
on both AAP and SIMH. All 736 outcomes pass, including 5728
positive vector/model checks and 20 intended negative outcomes.
Check source, object, image, map, log and actual printer hashes;
no new target errors. Five original queue obligations joined as
bounded PASS, not full context or cost qualification.

Bounded dynamic ledger: 45 PASS, three failed/suspect roots,
73 remaining without a bounded completed test. The complete
original queue also contains semantic, lowering and form
obligations; this is not the global percentage of completion.

One manual test registered. Existing 36 ownership issues remain.
No obsolete retry files were created in this block.
Manifest PDP6-GCC-SCALAR-ADDRESS-20261208-V315.json.
SHA256 e09b6ed8b18f1e1ec17f6e74299c24d451996127d64ef988accaa93ebb329369.
Keep testing independently; repair confirmed failures together
after coverage, as requested. No compiler change, installation,
commit or KA10 integration. source_complete=false.
