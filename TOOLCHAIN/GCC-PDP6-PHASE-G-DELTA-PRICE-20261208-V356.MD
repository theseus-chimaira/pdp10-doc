# PDP-6 GCC Phase G incremental cost evidence v356

2026-12-08. Reuse source-bound independent result and timing oracles
for the 59 new normalized form keys recorded in v355. Preserve all
578 distinct linked machine words (6039 occurrences), including
actual AC, X and Y fields. No reclassification.

| Domain | Intervals |
|---|---:|
| Word | 70562 |
| Control | 561 |
| Shift | 895 |
| Byte | 210 |
| Division | 27 |
| Total | 72255 |

All intervals pass independent result and nominal IT0 timing checks.
Repeat output byte-identical; all 15 missing/duplicate/incorrect-tick
negative controls rejected. The byte domain uses direct inner byte
addresses and disjoint cells; indexed address and word data domains
are selected bounded contexts. Exact machine-word identity does not
establish every dynamic operand or memory request sequence. These
are isolated AAP probe intervals, not application elapsed times.
Verify source anchors, binary/vector/sample/log hashes and complete
ordered vector-to-word mapping. No installed changes, source merge,
or full G5/G6 acceptance.

Manifest PDP6-GCC-PHASE-G-DELTA-PRICE-20261208-V356.json.
SHA256 4b44ba3a230e2123abbcb8cb08c33e86200f8fcd28a7733a0bfb942a1d64b385.
Raw report SHA256 1a027eee03f245b394676ab5894387054b182942445ba581cf7bee0a792e798b.
Evidence HOME/tmp/gcc-phase-g-delta-price-v356.fo7TDHv1.
