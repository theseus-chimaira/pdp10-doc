# DSH direct readers and shared argv arena V329-V332

Private minimal GCC non-PURE experiments on V327, existing V319
SIMH correction and exact observer. No new handwritten ASM,
kernel, compiler, resource-limit or stack-reserve change.

V329 reuses the existing exact-record u_text_getpacked_fd interface
for SOURCE and shared stdin. FILE retains the stream position; no
19-word buffered reader survives nested evaluation. SOURCE frame
30->11 words, image -14. The V311 selected parser, recompiled against
the changed native header, produces a byte-identical DOBJ. Existing
parser entry and pull callback retain their native ABI. No claim
about hosted ABI or other shell profiles.

V330 stores the OPTIND cursor once per local frame (duplicate LOCAL
of that slot is already refused), reducing each function frame20->17.
Promoted argv pointer vectors use the same main-owned LIFO arena as
payloads, with the original heap fallback and cleanup. Arena336
size-only; arena360 selected for combined pressure comparison.
All argument and LOCAL limits unchanged.

V331 uses the direct decoder also for substitution output. The
private DSH native buffered text library is replaced by a C-only
specialization of the exact common text.c decoder, retaining header,
short read, oversized-record drain, padding and failure semantics.
The reusable buffered library outside this private DSH link remains.
Existing V18 fixture adapted to the FD API: both reference and
candidate 2896 length/transfer combinations and boundary/failure
cases PASS. Testkit tests/host/daimos-dsh-direct-text-20261211-v331.sh.
V331 exact DXR replay SHA256
926e23e975e2ceabd70b369527f4f0230ac6e65c5b1b5a620d0e3481457c5ea3.

| Variant | Image | Arena | Raw BRK peak | VM peak | SP peak |
| --- | ---: | ---: | ---: | ---: | ---: |
| V327 | 10638 | 312 | 12396 | 13312 | 12244 |
| V329 | 10624 | 312 | 12393 | 13312 | 12206 |
| V330-360 | 10622 | 360 | 12355 | 13312 | 12245 |
| V331 | 10586 | 360 | 12341 | 13312 | 12245 |
| V332-bestfit | 10595 | 360 | 12379 | 13312 | 12245 |

All measured variants12 individual combined pressure probes PASS,
no heap-invalid or stack-range diagnostics. V331 observed43 words
stack margin, not a universal bound. Original V245 distinct and
repeated10 probes each PASS BRK/VM12288/live0/SP12103. V217 native
multiline reader21 PASS BRK/VM12288/live0/SP11952. LOCAL/OPTIND35
PASS BRK/VM12288/live0/SP12047. Isolated substitution10 PASS,
BRK/VM12288/live0/SP11874. V331 has98 individual probes in six
accepted native runs, plus40 passed probes in the incomplete profile.
Original full profile40 PASS then
bg-source-wait-04 timeout: worker already exited, console input
incomplete at "... CAT /CONFIG/V1". V319 fix therefore does not
eliminate all input stalls; attribution of remaining failure open.
No invalid observer diagnostics. Comparable repeated background
worker observations V327 56758 vs V331 56779 user instructions;
not full timing or kernel/syscall cost. Direct record reads can
increase READ calls for short lines; whole-shell speed unmeasured.

V332 removes native-unused glob name scratch and lowers short RUN
capacity40->31. Actual BSS saving only3 due to other union member.
First-fit variant image10586/reserve449 size-only. Best-fit (reuse
V317 lower split) image10595/reserve440, observer binding recognizes
exact MOVEI AC3,free_list / MOVEI AC2,0 / SKIPN AC1,free_list
sequence instead of adjacent pair. Existing read-only observation
unchanged. Best-fit combined external91 vs V331 53, rejected tradeoff.

V331 combined peak is one parser allocation52+1 header. At that
instant49 free lower words in4 holes, largest35. Perfect packing
alone would still lack4 words for this exact live occupancy.
Original two pressure fixtures regain 12KW; combined remains13KW.
Full depth/SOURCE, DSH swap, post-init DATA reachability, allocation
refusal, KCC/standard/overlay, simulator stability and release
qualification remain open. No install or merge, V303 unchanged.

Research sources, scripts, hashes and measurements:
daimos-tools/research/p10super-v329-v332/.
